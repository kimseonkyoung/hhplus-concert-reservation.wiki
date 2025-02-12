## 1. 프로시저 방식
#### 콘서트 메타데이터 20개 생성

```
DELIMITER //

CREATE PROCEDURE InsertConcertMetaData()
BEGIN
    IF (SELECT COUNT(*) FROM concert) = 0 THEN
        INSERT INTO concert (title)
        VALUES 
            ('Super Music Festival'),
            ('Rock Legends Night'),
            ('Jazz & Wine Festival'),
            ('Hip-Hop All Stars'),
            ('Classical Symphony Night'),
            ('EDM Rave Party'),
            ('Indie Acoustic Live'),
            ('K-Pop Super Concert'),
            ('90s Retro Concert'),
            ('Metal Mayhem'),
            ('Folk Song Gathering'),
            ('Reggae Vibes Night'),
            ('Opera Gala'),
            ('Blues & Soul Festival'),
            ('Punk Rock Festival'),
            ('Synthwave Dreams'),
            ('World Music Carnival'),
            ('Latin Fiesta'),
            ('Big Band Swing Night'),
            ('Lo-Fi Chill Out');
    END IF;
END //

DELIMITER ;
```
#### 콘서트 메타데이터 하나당 스케줄 5개 생성(총 200개)
```
DELIMITER //

CREATE PROCEDURE InsertConcertScheduleData()
BEGIN
    INSERT INTO concert_schedule (concert_id, date)
    SELECT 
        c.id, 
        DATE_ADD(NOW(), INTERVAL n DAY)  -- 5일 동안 공연
    FROM concert c
    JOIN (SELECT 1 AS n UNION ALL SELECT 2 UNION ALL SELECT 3 UNION ALL SELECT 4 UNION ALL SELECT 5) t;
END //

DELIMITER ;

```


#### 콘서트 일정 하나당 5만개 좌석 생성(총 500,000개)
```
DELIMITER //

CREATE PROCEDURE InsertSeatData()
BEGIN
    DECLARE schedule_count INT;
    DECLARE schedule_index INT DEFAULT 0;
    DECLARE current_schedule_id BIGINT;

    -- concert_schedule 개수 가져오기
    SELECT COUNT(*) INTO schedule_count FROM concert_schedule;

    -- schedule_index 가 schedule_count 보다 작을 때까지 반복
    WHILE schedule_index < schedule_count DO
        -- 현재 schedule_id 가져오기
        SELECT id INTO current_schedule_id 
        FROM concert_schedule 
        ORDER BY id ASC 
        LIMIT 1 OFFSET schedule_index;

        -- 좌석 삽입 루프
        SET @seat_no = 1;
        WHILE @seat_no <= 50000 DO
            INSERT INTO seat (concert_schedule_id, no, price, status)
            VALUES (
                current_schedule_id, 
                @seat_no, 
                CASE 
                    WHEN @seat_no BETWEEN 1 AND 1000 THEN 200000  -- 앞자리 1000석 20만원
                    WHEN @seat_no BETWEEN 1001 AND 29999 THEN 100000  -- 중간자리 29000석 10만원
                    ELSE 50000  -- 나머지 5만원
                END,
                ELT(FLOOR(1 + RAND() * 3), 'PROGRESS', 'AVAILABLE', 'SOLD')  -- 랜덤 좌석 상태
            );
            SET @seat_no = @seat_no + 1;
        END WHILE;

        -- 다음 schedule_id로 이동
        SET schedule_index = schedule_index + 1;
    END WHILE;
END //

DELIMITER ;

```

```
CALL InsertConcertMetaData();
CALL InsertConcertScheduleData();
CALL InsertSeatData();
```

## 2. CSV Load Data Infile

#### 콘서트 메타데이터 200개 생성
```
import java.io.BufferedWriter;
import java.io.FileWriter;
import java.io.IOException;
import java.util.Random;

public class ConcertCSVGenerator {
    private static final int TOTAL_CONCERTS = 500;
    private static final String OUTPUT_FILE = "./db-data/concert.csv";

    // ✅ 랜덤 콘서트명 생성 배열
    private static final String[] ADJECTIVES = {
            "Amazing", "Fantastic", "Legendary", "Iconic", "Unforgettable",
            "Spectacular", "Electric", "Vibrant", "Magical", "Ultimate"
    };

    private static final String[] GENRES = {
            "Rock", "Jazz", "Pop", "Classical", "Hip-Hop",
            "EDM", "Indie", "Metal", "Blues", "Reggae"
    };

    private static final String[] EVENTS = {
            "Festival", "Concert", "Live Show", "Experience", "Night"
    };

    public static void main(String[] args) {
        FileUtil.ensureDbDataFolder();
        try (BufferedWriter writer = new BufferedWriter(new FileWriter(OUTPUT_FILE))) {
            // ✅ 헤더 추가 (MySQL에서 IGNORE 1 LINES 옵션 사용 가능)
            writer.write("id,title\n");

            Random rand = new Random();
            for (int i = 1; i <= TOTAL_CONCERTS; i++) {
                String title = generateRandomConcertName(rand);
                writer.write(String.format("%d,%s\n", i, title));  // ✅ 줄바꿈 추가됨
            }
            System.out.println("✅ concert.csv 파일 생성 완료: " + OUTPUT_FILE);
        } catch (IOException e) {
            e.printStackTrace();
        }
    }

    // ✅ 랜덤 콘서트명 생성 메서드
    private static String generateRandomConcertName(Random rand) {
        String adjective = ADJECTIVES[rand.nextInt(ADJECTIVES.length)];
        String genre = GENRES[rand.nextInt(GENRES.length)];
        String event = EVENTS[rand.nextInt(EVENTS.length)];
        return adjective + " " + genre + " " + event;
    }
}
```
#### 콘서트 스케줄 1백만개 생성
```
import java.io.BufferedWriter;
import java.io.FileWriter;
import java.io.IOException;
import java.time.LocalDate;
import java.util.Random;

public class ConcertScheduleCSVGenerator {
    private static final int TOTAL_CONCERTS = 500;
    private static final int TOTAL_SCHEDULES = 100000;
    private static final String OUTPUT_FILE = "./db-data/concert_schedule.csv";

    public static void main(String[] args) {
        FileUtil.ensureDbDataFolder();
        try (BufferedWriter writer = new BufferedWriter(new FileWriter(OUTPUT_FILE))) {
            Random rand = new Random();
            for (int i = 1; i <= TOTAL_SCHEDULES; i++) {
                int concertId = (i % TOTAL_CONCERTS) + 1;
                LocalDate date = LocalDate.now().plusDays(rand.nextInt(500) + 1);
                writer.write(String.format("%d,%s\n", concertId, date));
            }
            System.out.println("✅ concert_schedule.csv 파일 생성 완료: " + OUTPUT_FILE);
        } catch (IOException e) {
            e.printStackTrace();
        }
    }
}

```
#### 콘서트 좌석 1천만개 생성
```
package kr.hhplus.be.server.csv;

import kr.hhplus.be.server.utils.FileUtil;

import java.io.BufferedWriter;
import java.io.FileWriter;
import java.io.IOException;
import java.util.Random;

public class SeatCSVGenerator {
    private static final int TOTAL_SCHEDULES = 100000;
    private static final int TOTAL_SEATS = 10000000;
    private static final String OUTPUT_FILE = "./db-data/seat.csv";

    public static void main(String[] args) {
        FileUtil.ensureDbDataFolder();
        try (BufferedWriter writer = new BufferedWriter(new FileWriter(OUTPUT_FILE))) {
            Random rand = new Random();
            int seatCount = 0;
            for (int scheduleId = 1; scheduleId <= TOTAL_SCHEDULES; scheduleId++) {
                int totalSeats = 100 + rand.nextInt(200);
                for (int seatNo = 1; seatNo <= totalSeats; seatNo++) {
                    int price = (seatNo <= 10) ? 200000 : (seatNo <= 50) ? 100000 : 50000;
                    String status = getRandomStatus(rand);
                    writer.write(String.format("%d,%d,%d,%s\n", scheduleId, seatNo, price, status));
                    seatCount++;
                    if (seatCount >= TOTAL_SEATS) break;
                }
                if (seatCount >= TOTAL_SEATS) break;
            }
            System.out.println("✅ seat.csv 파일 생성 완료: " + OUTPUT_FILE);
        } catch (IOException e) {
            e.printStackTrace();
        }
    }

    private static String getRandomStatus(Random rand) {
        String[] statuses = {"PROGRESS", "AVAILABLE", "SOLD"};
        return statuses[rand.nextInt(statuses.length)];
    }
}
```

해당 스크립트 파일을 프로젝트 루트에 패키지를 만들어 넣습니다.

```
public class InsertCSVSQLGenerator {
    private static final java.lang.String OUTPUT_FILE = "./db-data/insert_csv.sql";

    public InsertCSVSQLGenerator() { /* compiled code */ }

    public static void main(java.lang.String[] strings) { /* compiled code */ }
}
```
이 스크립트 파일도 생성합니다.

마찬가지로 루트에 uilts라는 패키지를 생성해

```
package kr.hhplus.be.server.utils;

import java.io.*;
import java.nio.file.*;

public class FileUtil {
    public static void ensureDbDataFolder() {
        Path path = Paths.get("./db-data");
        if (!Files.exists(path)) {
            try {
                Files.createDirectory(path);
                System.out.println("✅ `db-data` 폴더 생성 완료");
            } catch (IOException e) {
                e.printStackTrace();
                System.err.println("❌ `db-data` 폴더 생성 실패!");
            }
        }
    }
}
```
클래스 파일을 생성합니다.
이후 docker-compose.yml volumes에 
```
- ./db-data:/docker-entrypoint-initdb.d
```
를 추가합니다. ./db-data 부분은 루트 경로에 생성한 패키지명을 적으시면 됩니다.

이후 절차


|-- | -- | --|
|1️⃣ Java로 CSV 파일 생성 | XXX.csv, XXX.csv, XXX.csv 파일 생성 | java XXXCSVGeneratorjava |XXXCSVGeneratorjava XXXCSVGenerator|
|2️⃣ Docker 컨테이너 실행 | MySQL 컨테이너 실행 (db-data 폴더 공유) | docker-compose up -d|
|3️⃣ MySQL 컨테이너 접속 | MySQL 내부에서 CSV 파일 로드 준비 | docker exec -it mysql_container mysql -u root -p|
|4️⃣ insert_csv.sql실행 | CSV 파일을 MySQL에 삽입 (LOAD DATA INFILE) | docker exec -it mysql_container mysql -u root -p -e "SOURCE /docker-entrypoint-initdb.d/insert_csv.sql;"|
|5️⃣ 데이터 확인 | 삽입된 데이터 개수 확인 | SELECT COUNT(*) FROM user;SELECT COUNT(*) FROM XXX;SELECT COUNT(*) FROM XXX;|

### insert_csv.sql 파일을 db-data/ 폴더에 생성하여 한 번에 실행 예시

```
LOAD DATA INFILE '/docker-entrypoint-initdb.d/concert.csv'
INTO TABLE concert
FIELDS TERMINATED BY ','
LINES TERMINATED BY '\n'
IGNORE 1 LINES
(id, title);
```



