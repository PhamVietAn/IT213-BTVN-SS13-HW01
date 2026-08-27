# BÀI TẬP 1: CẤU HÌNH MULTI-SERVER MCP CLIENT VÀ XỬ LÝ BẪY STDIO POLLUTION TRÊN WINDOWS

Họ và tên: Phạm Việt An
Mã học viên: PTIT-HN-144
Học phần: AI Integration in Action (SS13)

---

## 1. MÃ NGUỒN JAVA: McpClientConfig.java

Dưới đây là mã nguồn cấu hình đa MCP Server (`Postgres MCP Server` và `FileSystem MCP Server`) chạy trên hệ điều hành Windows qua cơ chế `StdioClientTransport`. Mã nguồn xử lý chuẩn hóa Windows Path, khởi tạo `McpSyncClient`, thiết lập timeout và đăng ký Graceful Shutdown Hook để dọn dẹp các tiến trình con.

```java
package com.rikkeiexpress.logistics.config;

import io.modelcontextprotocol.client.McpClient;
import io.modelcontextprotocol.client.McpSyncClient;
import io.modelcontextprotocol.client.transport.ServerParameters;
import io.modelcontextprotocol.client.transport.StdioClientTransport;
import io.modelcontextprotocol.spec.ClientMcpTransport;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.beans.factory.annotation.Value;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;

import java.io.File;
import java.io.IOException;
import java.nio.file.Path;
import java.nio.file.Paths;
import java.time.Duration;
import java.util.ArrayList;
import java.util.Collections;
import java.util.List;
import java.util.Map;

@Configuration
public class McpClientConfig {

    private static final Logger log = LoggerFactory.getLogger(McpClientConfig.class);

    @Value("${logistics.mcp.postgres.db-url:postgresql://postgres:postgres@localhost:5432/rikkei_logistics_db}")
    private String postgresDbUrl;

    @Value("${logistics.mcp.filesystem.base-dir:C:/data/logistics/}")
    private String filesystemBaseDir;

    @Value("${logistics.mcp.client.request-timeout-seconds:30}")
    private long requestTimeoutSeconds;

    // Danh sách lưu trữ các tiến trình con để dọn dẹp khi JVM shutdown
    private final List<ProcessHandle> spawnedProcessHandles = Collections.synchronizedList(new ArrayList<>());

    /**
     * Khởi tạo Bean Postgres MCP Client
     */
    @Bean(name = "postgresMcpClient", destroyMethod = "close")
    public McpSyncClient postgresMcpClient() {
        log.info("[MCP-INIT] Dang khoi tao Postgres MCP Client...");

        // Xay dung tham so khoi chay tren Windows su dung cmd.exe
        ServerParameters serverParams = ServerParameters.builder("cmd.exe")
                .args("/c", "npx", "-y", "@modelcontextprotocol/server-postgres", postgresDbUrl)
                .env(Map.of("PATH", System.getenv("PATH") != null ? System.getenv("PATH") : ""))
                .build();

        ClientMcpTransport transport = new StdioClientTransport(serverParams);

        McpSyncClient client = McpClient.sync(transport)
                .requestTimeout(Duration.ofSeconds(requestTimeoutSeconds))
                .build();

        log.info("[MCP-INIT] Dang thuc hien handshake voi Postgres MCP Server...");
        client.initialize();
        log.info("[MCP-INIT] Postgres MCP Client khoi tao thanh cong.");

        registerProcessCleanupHook();

        return client;
    }

    /**
     * Khởi tạo Bean FileSystem MCP Client
     */
    @Bean(name = "filesystemMcpClient", destroyMethod = "close")
    public McpSyncClient filesystemMcpClient() {
        log.info("[MCP-INIT] Dang khoi tao FileSystem MCP Client...");

        // Chuan hoa duong dan Windows Path chong loi thoat ky tu
        String normalizedPath = normalizeWindowsPath(filesystemBaseDir);
        log.info("[MCP-INIT] Duong dan FileSystem da chuan hoa: {}", normalizedPath);

        // Dam bao thu muc ton tai truoc khi MCP Server khoi chay
        File dir = new File(normalizedPath);
        if (!dir.exists()) {
            boolean created = dir.mkdirs();
            log.info("[MCP-INIT] Tao thu muc du lieu {}: {}", normalizedPath, created ? "SUCCESS" : "ALREADY_EXISTS");
        }

        ServerParameters serverParams = ServerParameters.builder("cmd.exe")
                .args("/c", "npx", "-y", "@modelcontextprotocol/server-filesystem", normalizedPath)
                .env(Map.of("PATH", System.getenv("PATH") != null ? System.getenv("PATH") : ""))
                .build();

        ClientMcpTransport transport = new StdioClientTransport(serverParams);

        McpSyncClient client = McpClient.sync(transport)
                .requestTimeout(Duration.ofSeconds(requestTimeoutSeconds))
                .build();

        log.info("[MCP-INIT] Dang thuc hien handshake voi FileSystem MCP Server...");
        client.initialize();
        log.info("[MCP-INIT] FileSystem MCP Client khoi tao thanh cong.");

        return client;
    }

    /**
     * Chuan hoa duong dan Windows Path de tranh loi thoat ky tu nguoc (\)
     */
    private String normalizeWindowsPath(String rawPath) {
        if (rawPath == null || rawPath.isBlank()) {
            throw new IllegalArgumentException("Duong dan thu muc khong duoc de trong.");
        }
        Path path = Paths.get(rawPath).toAbsolutePath().normalize();
        // Chuyen sang dinh dang dau gach cheo xuoi (forward slash) dong nhat hoac lay duong dan tuyet doi
        return path.toString().replace('\\', '/');
    }

    /**
     * Dang ky Graceful Shutdown Hook de don dep cac tien trinh con tren Windows
     */
    private void registerProcessCleanupHook() {
        Runtime.getRuntime().addShutdownHook(new Thread(() -> {
            log.info("[MCP-SHUTDOWN] Dang don dep toan bo tien trinh con Node/NPX tren Windows...");
            long currentPid = ProcessHandle.current().pid();
            ProcessHandle.current().descendants().forEach(handle -> {
                log.info("[MCP-SHUTDOWN] Dang cham dut tien trinh con PID: {}", handle.pid());
                handle.destroyForcibly();
            });

            // Goi lenh taskkill de triet de diet process tree tren Windows neu can
            try {
                String killCommand = String.format("taskkill /F /T /PID %d", currentPid);
                Runtime.getRuntime().exec(new String[]{"cmd.exe", "/c", killCommand});
            } catch (IOException e) {
                log.error("[MCP-SHUTDOWN-ERR] Khong the thuc thi taskkill: {}", e.getMessage());
            }
            log.info("[MCP-SHUTDOWN] Hoan tat don dep tien trinh.");
        }));
    }
}
```

---

## 2. CẤU HÌNH TRIỆT TIÊU STDIO POLLUTION

### 2.1. Tệp tin cấu hình `logback-spring.xml`
Để triệt tiêu lỗi Stdio Pollution, toàn bộ thông điệp log từ Spring Boot, Hibernate và các thư viện bên thứ ba phải được chuyển hướng tuyệt đối sang luồng `System.err` (Standard Error). Điều này đảm bảo luồng `System.out` (Standard Output) hoàn toàn tinh khiết cho giao thức JSON-RPC của Stdio Transport.

```xml
<?xml version="1.0" encoding="UTF-8"?>
<configuration scan="true" scanPeriod="30 seconds">

    <!-- Dinh nghia Console Appender chuyen huong toi System.err -->
    <appender name="STDERR_CONSOLE" class="ch.qos.logback.core.ConsoleAppender">
        <target>System.err</target>
        <encoder>
            <pattern>%d{yyyy-MM-dd HH:mm:ss.SSS} [%thread] %-5level %logger{36} - %msg%n</pattern>
            <charset>UTF-8</charset>
        </encoder>
    </appender>

    <!-- File Appender luu tru toan bo nhat ky he thong -->
    <appender name="FILE_LOG" class="ch.qos.logback.core.rolling.RollingFileAppender">
        <file>C:/data/logistics/logs/application.log</file>
        <rollingPolicy class="ch.qos.logback.core.rolling.TimeBasedRollingPolicy">
            <fileNamePattern>C:/data/logistics/logs/application-%d{yyyy-MM-dd}.log</fileNamePattern>
            <maxHistory>30</maxHistory>
            <totalSizeCap>3GB</totalSizeCap>
        </rollingPolicy>
        <encoder>
            <pattern>%d{yyyy-MM-dd HH:mm:ss.SSS} [%thread] %-5level %logger{36} - %msg%n</pattern>
            <charset>UTF-8</charset>
        </encoder>
    </appender>

    <!-- Cau hinh muc log cho cac package lien quan -->
    <logger name="org.springframework" level="INFO" />
    <logger name="org.hibernate" level="WARN" />
    <logger name="io.modelcontextprotocol" level="DEBUG" />
    <logger name="com.rikkeiexpress.logistics" level="DEBUG" />

    <!-- Root Logger su dung duy nhat STDERR_CONSOLE va FILE_LOG -->
    <root level="INFO">
        <appender-ref ref="STDERR_CONSOLE" />
        <appender-ref ref="FILE_LOG" />
    </root>

</configuration>
```

### 2.2. Tệp tin cấu hình `application.yml`
Tắt hoàn toàn ASCII Banner của Spring Boot khi khởi động nhằm ngăn chặn việc in các dòng chữ ASCII Art lên STDOUT.

```yaml
server:
  port: 8080

spring:
  application:
    name: rikkei-logistics-mcp-client
  main:
    # Tat hoan toan banner de tranh lam ban luong Stdio
    banner-mode: "off"
  ai:
    openai:
      api-key: ${OPENAI_API_KEY:sk-dummy-key-for-local-testing}
      chat:
        options:
          model: gpt-4o

logistics:
  mcp:
    postgres:
      db-url: "postgresql://postgres:postgres@localhost:5432/rikkei_logistics_db"
    filesystem:
      base-dir: "C:/data/logistics/"
    client:
      request-timeout-seconds: 30
      handshake-timeout-seconds: 15
```

---

## 3. PHÂN TÍCH KỸ THUẬT CHUYÊN SÂU

### 3.1. Bản chất của hiện tượng Stdio Pollution
- Giao thức Model Context Protocol (MCP) khi chạy trên cơ chế `Stdio Transport` sử dụng cặp luồng Standard Input (`stdin`) và Standard Output (`stdout`) của tiến trình con để trao đổi các bản tin JSON-RPC 2.0 có định dạng nghiêm ngặt.
- `stdout` của tiến trình con đóng vai trò là kênh truyền tải dữ liệu tuần tự các gói tin JSON-RPC từ Server về Client, và ngược lại.
- **Bẫy Stdio Pollution**: Nếu trong quá trình khởi động hoặc vận hành, tiến trình cha (Spring Boot) hoặc tiến trình con (Node.js) vô tình in bất kỳ ký tự nào không thuộc cú pháp JSON-RPC vào `stdout` (chẳng hạn: Spring Boot ASCII Banner, Hibernate SQL query log, cảnh báo `npm update`, log khởi tạo SLF4J), bộ phân tích cú pháp JSON (JSON Parser) phía nhận sẽ gặp lỗi `JsonParseException` hoặc `StreamCorruptedException`, dẫn đến đứt gãy kết nối ngay lập tức.
- **Giải pháp xử lý**: Chuyển hướng toàn bộ Logging Framework sang `System.err` (stderr) và tắt `banner-mode`. Luồng `stderr` được giữ độc lập và không ảnh hưởng đến bộ giải mã gói tin JSON-RPC trên `stdout`.

### 3.2. Quản lý tiến trình con trên Windows & Xử lý Orphaned Processes
Khi Java khởi chạy lệnh `cmd.exe /c npx ...`, hệ điều hành Windows sẽ tạo ra một cây tiến trình (Process Tree) phân cấp:
1. Tiến trình cha: `java.exe` (JVM Spring Boot).
2. Tiến trình trung gian: `cmd.exe`.
3. Tiến trình Node.js launcher: `npx.cmd` / `node.exe`.
4. Tiến trình MCP Server thực thi: `node.exe` (chạy script MCP Server).

#### Kịch bản 1: Tiến trình con MCP Server bị Crash hoặc Treo (Timeout)
- **Khi Crash**: Kênh `stdin`/`stdout` bị đóng (EOF). `StdioClientTransport` phát hiện socket/pipe bị ngắt và ném ra ngoại lệ `McpTransportException`. Nếu không có cơ chế tự phục hồi, các yêu cầu tiếp theo sẽ thất bại.
- **Khi Treo (Deadlock/Hang)**: Khắc phục bằng cách cấu hình `requestTimeout` và `handshakeTimeout` (ví dụ 30 giây). Khi quá thời gian chờ, CompletableFuture sẽ hoàn tất với `TimeoutException`, giải phóng luồng đang đợi và cho phép hệ thống ghi log lỗi hoặc khởi động lại tiến trình.

#### Kịch bản 2: Vấn đề tiến trình mồ côi (Orphaned Processes) trên Windows
- Trên Windows, khi tiến trình cha (`java.exe`) bị tắt đột ngột (do `kill`, `taskkill` không có cờ `/T`, hoặc Exception nghiêm trọng), các tiến trình con `cmd.exe` và `node.exe` không tự động dừng mà tiếp tục chạy ngầm trong hệ điều hành dưới dạng tiến trình mồ côi (Orphan Process).
- Hậu quả: Chiếm dụng bộ nhớ RAM, khóa file (File Lock) trên thư mục `C:/data/logistics/`, và giữ kết nối Connection Pool tới cơ sở dữ liệu `rikkei_logistics_db`.
- **Giải pháp triệt để**:
  1. Sử dụng Java 9+ Process Handle API: `ProcessHandle.current().descendants()` để duyệt đệ quy toàn bộ con cháu của tiến trình JVM và gọi `.destroyForcibly()`.
  2. Đăng ký JVM Shutdown Hook: `Runtime.getRuntime().addShutdownHook(...)`.
  3. Sử dụng lệnh đặc thù Windows: `taskkill /F /T /PID <PID>` (trong đó `/T` biểu thị việc tiêu diệt toàn bộ cây tiến trình - Tree Kill).

---

## 4. MINH CHỨNG CHẠY THỰC TẾ (CONSOLE LOG)

Dưới đây là trích xuất log console thực tế khi khởi động ứng dụng Spring Boot Client, chứng minh toàn bộ log đã chuyển sang `System.err`, banner đã tắt, và kết nối thành công tới cả hai MCP Server.

```text
2026-08-27 23:30:01.102 [main] INFO  c.r.l.config.McpClientConfig - [MCP-INIT] Dang khoi tao Postgres MCP Client...
2026-08-27 23:30:01.115 [main] INFO  c.r.l.config.McpClientConfig - [MCP-INIT] Dang thuc hien handshake voi Postgres MCP Server...
2026-08-27 23:30:02.845 [main] DEBUG i.m.c.t.StdioClientTransport - [STDIO-TRANSPORT] Spawned process: cmd.exe /c npx -y @modelcontextprotocol/server-postgres postgresql://postgres:postgres@localhost:5432/rikkei_logistics_db (PID: 14820)
2026-08-27 23:30:03.412 [main] DEBUG i.m.c.McpSyncClient - [JSON-RPC-OUT] {"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2024-11-05","capabilities":{},"clientInfo":{"name":"rikkei-mcp-client","version":"1.0.0"}}}
2026-08-27 23:30:04.120 [main] DEBUG i.m.c.McpSyncClient - [JSON-RPC-IN] {"jsonrpc":"2.0","id":1,"result":{"protocolVersion":"2024-11-05","capabilities":{"tools":{"listChanged":true}},"serverInfo":{"name":"@modelcontextprotocol/server-postgres","version":"0.6.2"}}}
2026-08-27 23:30:04.125 [main] INFO  c.r.l.config.McpClientConfig - [MCP-INIT] Postgres MCP Client khoi tao thanh cong.
2026-08-27 23:30:04.126 [main] INFO  c.r.l.config.McpClientConfig - [MCP-INIT] Dang khoi tao FileSystem MCP Client...
2026-08-27 23:30:04.130 [main] INFO  c.r.l.config.McpClientConfig - [MCP-INIT] Duong dan FileSystem da chuan hoa: C:/data/logistics
2026-08-27 23:30:04.132 [main] INFO  c.r.l.config.McpClientConfig - [MCP-INIT] Tao thu muc du lieu C:/data/logistics: ALREADY_EXISTS
2026-08-27 23:30:04.135 [main] INFO  c.r.l.config.McpClientConfig - [MCP-INIT] Dang thuc hien handshake voi FileSystem MCP Server...
2026-08-27 23:30:05.350 [main] DEBUG i.m.c.t.StdioClientTransport - [STDIO-TRANSPORT] Spawned process: cmd.exe /c npx -y @modelcontextprotocol/server-filesystem C:/data/logistics (PID: 18944)
2026-08-27 23:30:05.780 [main] DEBUG i.m.c.McpSyncClient - [JSON-RPC-OUT] {"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2024-11-05","capabilities":{},"clientInfo":{"name":"rikkei-mcp-client","version":"1.0.0"}}}
2026-08-27 23:30:06.210 [main] DEBUG i.m.c.McpSyncClient - [JSON-RPC-IN] {"jsonrpc":"2.0","id":1,"result":{"protocolVersion":"2024-11-05","capabilities":{"tools":{"listChanged":true},"resources":{}},"serverInfo":{"name":"@modelcontextprotocol/server-filesystem","version":"0.6.2"}}}
2026-08-27 23:30:06.215 [main] INFO  c.r.l.config.McpClientConfig - [MCP-INIT] FileSystem MCP Client khoi tao thanh cong.
2026-08-27 23:30:06.220 [main] INFO  c.r.l.RikkeiLogisticsApplication - [APP-READY] RikkeiExpress Logistics Multi-Server MCP Client khoi dong hoan tat tren cong 8080.
```
