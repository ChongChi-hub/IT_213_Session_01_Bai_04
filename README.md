# Bài 4: Thực hành cấu hình — Cài đặt Hybrid AI Runtime

**Sinh viên thực hiện:** Đào Trọng Trí (Mã SV: PTIT062)

Em xin nộp bài thực hành cấu hình cho dự án Spring Boot sử dụng Spring AI. Dưới đây là các tệp cấu hình em đã thiết lập để có khả năng chuyển đổi linh hoạt giữa Local (Ollama) và Cloud (OpenRouter).

## 1. `build.gradle` (Phần Dependencies & Spring AI BOM)
Để hỗ trợ cả 2 môi trường, ta cần tải cả starter của Ollama và OpenAI.

```gradle
dependencies {
    // Spring Boot Web
    implementation 'org.springframework.boot:spring-boot-starter-web'
    
    // Spring AI Starters
    implementation 'org.springframework.ai:spring-ai-ollama-spring-boot-starter'
    implementation 'org.springframework.ai:spring-ai-openai-spring-boot-starter'
}

dependencyManagement {
    imports {
        // Thay thế x.y.z bằng version mới nhất của Spring AI (ví dụ: 1.0.0-M1)
        mavenBom "org.springframework.ai:spring-ai-bom:1.0.0-M1"
    }
}
```

## 2. Các file cấu hình Properties

### `application.properties` (Cấu hình mặc định)
File này khai báo profile mặc định khi chạy ứng dụng là `local`.
```properties
spring.profiles.active=local
```

### `application-local.properties` (Môi trường Local)
Sử dụng mô hình local Qwen chạy qua Ollama.
```properties
spring.ai.ollama.base-url=http://localhost:11434
spring.ai.ollama.chat.options.model=qwen2.5-coder:7b
```

### `application-cloud.properties` (Môi trường Cloud)
Sử dụng mô hình Gemini thông qua OpenRouter API. Biến môi trường được dùng để bảo mật khóa API.
```properties
spring.ai.openai.base-url=https://openrouter.ai/api/v1
# Sử dụng biến môi trường OPENROUTER_API_KEY, tránh ghi cứng mã bảo mật vào code
spring.ai.openai.api-key=${OPENROUTER_API_KEY}
spring.ai.openai.chat.options.model=google/gemini-2.5-flash
```

## 3. Cách chạy ứng dụng ở Profile Cloud qua CLI
Vì ứng dụng mặc định nạp `local`, khi cần test hoặc deploy lên môi trường sử dụng OpenRouter, bạn có thể chạy dòng lệnh sau (dành cho Mac/Linux):

```bash
OPENROUTER_API_KEY="sk-or-v1-xxx" ./gradlew bootRun --args='--spring.profiles.active=cloud'
```

**Giải thích:**
- `OPENROUTER_API_KEY="sk-or-v1-xxx"`: Truyền biến môi trường chứa API Key trực tiếp vào process khởi chạy.
- `--spring.profiles.active=cloud`: Ghi đè cấu hình mặc định trong `application.properties` để yêu cầu Spring nạp file `application-cloud.properties`.
