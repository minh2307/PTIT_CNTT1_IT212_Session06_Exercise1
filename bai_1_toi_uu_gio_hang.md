# BAI 1: THUC HANH TOI UU HOA LUU TRU GIO HANG (WHAT-IF SCENARIO & MULTIPLE OPTIONS)

## I. Phan tich boi canh va ly do thiet ke prompt da chieu

### 1. Phan tich boi canh
Gio hang (Shopping Cart) trong he thong thuong mai dien tu la mot chuc nang dac thu. Tan suat doc va ghi cua nguoi dung xay ra lien tuc moi khi ho duyet san pham, thay doi so luong hoac click them vao gio. Viec thiet ke he thong luu tru doc/ghi truc tiep vao co so du lieu quan he (RDBMS) truyen thong se gay ra nghen co chai (bottleneck) do han che ve IOPS cua o dia, dan den do tre lon cho toan bo trang web. Do do, viec nghien cuu mot kien truc luu tru dem (caching) hoac ket hop la bat buoc de giam tai cho he thong database loi va nang cao trai nghiem nguoi dung.

### 2. Ly do thiet ke prompt da chieu
Trong prompt engineering, ky thuat thiet ke prompt da chieu (multi-dimensional prompt) giup AI tiep can van de duoi nhieu goc do:
- Kich ban gia dinh (What-if Scenario): Giup kiem thu tinh ben bieu va tinh san sang cao (High Availability) cua he thong. AI khong chi de xuat cong nghe trong dieu kien ly tuong ma phai tinh den phuong an phong ve khi xay ra su co (failover).
- Nhieu lua chon (Multiple Options): Tranh viec AI dua ra mot cau tra loi duy nhat thien kien, tao co hoi so sanh phuong an phu hop nhat cho tung giai doan phat trien cua doanh nghiep.
- So sanh danh gia (Trade-offs): Buoc AI phai liet ke cac han che va uu diem chi tiet, tranh viec chon lua cong nghe cam tinh.
- Huong dan trien khai (Implementation): Tao ra ma nguon san sang san xuat (production-ready) nham kiem chung tinh kha thi ky thuat.

---

## II. Thiet ke Prompt toi uu (5 thanh phan)

Duoi day la prompt duoc thiet ke chat che theo 5 thanh phan chu chot de gui cho AI:

```text
[ROLE]
Ban la mot Kien truc su he thong (System Architect) va Chuyen gia toi uu hoa co so du lieu co hon 10 nam kinh nghiem trong cac he thong Thuong mai dien tu dat hang trieu giao dich moi ngay.

[CONTEXT]
He thong SpeedyCart hien dang dung co so du lieu quan he PostgreSQL de luu tru gio hang tam thoi cua khach hang. Khi luong truy cap tang cao, cac lenh INSERT/UPDATE/DELETE vao bang shopping_cart gay qua tai I/O, tang thoi gian phan hoi trang web len dang ke (hon 2 giay). Chung toi can thiet ke lai kien truc luu tru gio hang de toi uu hoa hieu nang va dam bao he thong hoat dong on dinh.

[TASK]
Hay phan tich va thiet ke kien truc luu tru gio hang moi thong qua cac yeu cau sau:
1. De xuat it nhat 3 phuong an cong nghe luu tru gio hang tam thoi (vi du: SQL Database, In-memory Redis Cache, Client-side Session/Cookie).
2. Lap bang so sanh chi tiet giua cac phuong an dua tren 4 tieu chi: Toc do doc/ghi, Tinh dong nhat du lieu, Kha nang chiu loi/mat mat du lieu, va Do phuc tap trien khai.
3. Kich ban gia dinh (What-if Scenario): Neu cum may chu Redis dot ngot crash hoac mat nguon, lam sao de gio hang cua khach hang khong bi mat hoan toan? Hay thiet ke co che luu tru ben vung (Redis RDB/AOF) ket hop co che fallback ghi tam xuong SQL khi Redis ngung hoat dong.
4. Trien khai (Implementation): Viet ma nguon Java Spring Boot thiet lap ket noi Redis Template an toan, cau hinh Connection Pool (Lettuce) co che do timeout de khong gay nghen thread pool cua ung dung.

[CONSTRAINTS]
- So sanh cac phuong an phai trung lap va phan tich ro mat loi/hai.
- Ma nguon Java phai dung tieu chuan Spring Boot hien dai, co comments giai thich ro rang va an toan voi cac tham so cau hinh.
- Trinh bay ro rang tung phan bang ngon ngu tieng Viet.

[OUTPUT FORMAT]
Cau tra loi cau truc thanh 4 phan tuong ung voi 4 yeu cau cua TASK, su dung dinh dang Markdown de de doc.
```

---

## III. Minh chung chay thuc te (AI Response Simulation)

Duoi day la phan phan hoi gia dinh tu AI khi nhan duoc prompt tren:

### 1. De xuat 3 phuong an cong nghe luu tru gio hang tam thoi

#### Phuong an 1: Luu tru tren Relational Database (SQL Database - PostgreSQL)
- Co che: Gio hang tam duoc luu vao mot bang trong he quan tri CSDL quan he. Moi thao tac them/sua/xoa duoc thuc hien truc tiep bang cac truy van SQL.
- Pham vi: Du lieu duoc luu tren o dia cung thong qua co che transaction ACID cua DB.

#### Phuong an 2: In-memory Cache (Redis Cache)
- Co ce: Gio hang duoc luu trong bo nho RAM cua Redis duoi dang Key-Value (vi du Key: `cart:{userId}`, Value: chuoi JSON cua gio hang).
- Pham vi: Du lieu luu o phia Server nhung nam tren RAM de truy cap voi do tre cuc thap (< 5ms).

#### Phuong an 3: Client-side Storage (Cookie / LocalStorage)
- Co che: Gio hang duoc serialized thanh chuoi JSON va luu vao trinh duyet cua nguoi dung thong qua Cookie hoac LocalStorage. Khi nguoi dung thanh toan, thong tin gio hang moi duoc gui len Server.
- Pham vi: Toan bo du lieu luu phia Client, Server khong can quan ly trang thai gio hang tam thoi.

### 2. Bang so sanh chi tiet cac phuong an

| Tieu chi | SQL Database (PostgreSQL) | In-memory Redis Cache | Client-side (Cookie/LocalStorage) |
| :--- | :--- | :--- | :--- |
| **Toc do doc/ghi** | Cham (do I/O dia va khoa dong/khoa bang) | Cuc nhanh (RAM, ho tro hang chuc nghin request/s) | Rat nhanh (khong ton chi phi mang phia Server) |
| **Tinh dong nhat** | Tuyet doi (ACID Transactions) | Dong nhat yeu (eventual consistency) neu ghi cache truoc | Kho kiem soat neu khach hang dang nhap tren nhieu thiet bi |
| **Kha nang chiu loi** | Cuc cao (khong mat mat du lieu, ho tro WAL) | Trung binh - Kha (co the mat vai giay du lieu neu dung AOF/RDB) | De mat (khi xoa cache trinh duyet, doi thiet bi) |
| **Do phuc tap** | Thap (de trien khai va truy van bang SQL) | Trung binh (can quan ly cache invalidation, setup cum Redis) | Thap den trung binh (can dong bo khi user login) |

### 3. Kich ban gia dinh (What-if Scenario): Redis Crash va Co che Fallback

De dam bao gio hang khong bi mat hoan toan khi Redis gap su co, kien truc he thong se ap dung giai phap hai lop nhu sau:

#### Buoc 1: Cau hinh ben vung hoa (Persistence) tren Redis
- Bat AOF (Append Only File) voi cau hinh `appendfsync everysec`: Moi giay Redis se ghi log cac lenh ghi xuong o dia. Neu crash, chi mat toi da 1 giay du lieu.
- Setup Redis Sentinel hoac Redis Cluster de tu dong chuyen doi sang node backup (Failover) khi node chinh gap su co.

#### Buoc 2: Thiet ke co che Fallback chu dong tai lop Code (Application Layer)
- Co che Write-behind/Cache-aside ket hop Hop le (Resilience4j Circuit Breaker):
  - Luong chay binh thuong: Ung dung doc/ghi gio hang vao Redis. Dong thoi chay mot Async Task (hoac dung Message Queue) de dong bo du lieu xuong PostgreSQL sau moi khoang thoi gian nhat dinh (hoac khi user thuc hien thanh toan).
  - Khi Redis ngung hoat dong (Crash): Circuit Breaker se chuyen sang trang thai OPEN. Ung dung se tu dong fallback qua doc/ghi truc tiep vao PostgreSQL (hoac su dung Client Cookie lam nguon backup tam thoi). Khi Redis khoi dong lai (Circuit Breaker HALF-OPEN -> CLOSED), ung dung se tu dong sync lai du lieu tu database len Redis.

### 4. Ma nguon Java Spring Boot cau hinh RedisTemplate an toan

Duoi day la lop cau hinh Spring Boot su dung thu vien Lettuce lam Redis Client, co thiet lap Connection Pooling va Timeout de tranh treo ung dung khi Redis gap su co:

```java
package com.speedycart.config;

import org.apache.commons.pool2.impl.GenericObjectPoolConfig;
import org.springframework.beans.factory.annotation.Value;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.data.redis.connection.RedisStandaloneConfiguration;
import org.springframework.data.redis.connection.lettuce.LettuceClientConfiguration;
import org.springframework.data.redis.connection.lettuce.LettuceConnectionFactory;
import org.springframework.data.redis.connection.lettuce.LettucePoolingClientConfiguration;
import org.springframework.data.redis.core.RedisTemplate;
import org.springframework.data.redis.serializer.GenericJackson2JsonRedisSerializer;
import org.springframework.data.redis.serializer.StringRedisSerializer;

import java.time.Duration;

@Configuration
public class RedisConfig {

    @Value("${spring.data.redis.host:localhost}")
    private String redisHost;

    @Value("${spring.data.redis.port:6379}")
    private int redisPort;

    @Value("${spring.data.redis.password:}")
    private String redisPassword;

    @Value("${spring.data.redis.timeout:2000}") // connection & read timeout in ms
    private int timeout;

    @Value("${spring.data.redis.lettuce.pool.max-active:8}")
    private int maxActive;

    @Value("${spring.data.redis.lettuce.pool.max-idle:8}")
    private int maxIdle;

    @Value("${spring.data.redis.lettuce.pool.min-idle:0}")
    private int minIdle;

    @Value("${spring.data.redis.lettuce.pool.max-wait:-1}")
    private int maxWait;

    @Bean
    public LettuceConnectionFactory redisConnectionFactory() {
        // 1. Setup Redis server info
        RedisStandaloneConfiguration serverConfig = new RedisStandaloneConfiguration();
        serverConfig.setHostName(redisHost);
        serverConfig.setPort(redisPort);
        if (!redisPassword.isEmpty()) {
            serverConfig.setPassword(redisPassword);
        }

        // 2. Setup Generic Object Pool (Apache Commons Pool 2)
        GenericObjectPoolConfig poolConfig = new GenericObjectPoolConfig();
        poolConfig.setMaxTotal(maxActive);
        poolConfig.setMaxIdle(maxIdle);
        poolConfig.setMinIdle(minIdle);
        poolConfig.setMaxWait(Duration.ofMillis(maxWait));

        // 3. Setup Lettuce Client configuration with connection timeout & pooling config
        LettuceClientConfiguration clientConfig = LettucePoolingClientConfiguration.builder()
                .commandTimeout(Duration.ofMillis(timeout))
                .shutdownTimeout(Duration.ofMillis(100))
                .poolConfig(poolConfig)
                .build();

        return new LettuceConnectionFactory(serverConfig, clientConfig);
    }

    @Bean
    public RedisTemplate<String, Object> redisTemplate(LettuceConnectionFactory connectionFactory) {
        RedisTemplate<String, Object> template = new RedisTemplate<>();
        template.setConnectionFactory(connectionFactory);

        // Su dung StringRedisSerializer cho Key
        StringRedisSerializer stringSerializer = new StringRedisSerializer();
        template.setKeySerializer(stringSerializer);
        template.setHashKeySerializer(stringSerializer);

        // Su dung GenericJackson2JsonRedisSerializer cho Value de de dang doc ghi Object phuc tap
        GenericJackson2JsonRedisSerializer jsonSerializer = new GenericJackson2JsonRedisSerializer();
        template.setValueSerializer(jsonSerializer);
        template.setHashValueSerializer(jsonSerializer);

        template.afterPropertiesSet();
        return template;
    }
}
```
