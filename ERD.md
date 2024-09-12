## 다이어그램
![HF_ERD](https://github.com/user-attachments/assets/9ddb9f21-d46e-4018-b8a8-21aa83a00204)

## 테이블 정의서

(작성 예정)

## 초기화 SQL
```sql
CREATE DATABASE IF NOT EXISTS hf;

USE hf;

DROP PROCEDURE IF EXISTS drop_all_tables;

SET FOREIGN_KEY_CHECKS = 0;

DELIMITER
$$
CREATE PROCEDURE drop_all_tables()
BEGIN
    DECLARE done INT DEFAULT FALSE;
    DECLARE tname VARCHAR(64);

    DECLARE table_cur CURSOR FOR SELECT
                                     table_name
                                 FROM information_schema.tables
                                 WHERE table_schema = 'hf';

    DECLARE CONTINUE HANDLER FOR NOT FOUND SET done = TRUE;
    OPEN table_cur;

    table_loop
    :
    LOOP
        FETCH table_cur INTO tname;
        IF done THEN LEAVE table_loop; END IF;
        SET @tname_schema = CONCAT('hf.', tname);
        SET @drop_table_sql = CONCAT('DROP TABLE IF EXISTS ', @tname_schema);
        PREPARE stmt FROM @drop_table_sql;
        EXECUTE stmt;
    END LOOP;

    CLOSE table_cur;
END;
$$

DELIMITER ;

CALL drop_all_tables();

SET FOREIGN_KEY_CHECKS = 1;

-- DB 스키마 정의 시작
-- 추후 ERD 작성 후 필요한 테이블 다 추가할 예정

CREATE TABLE members
(
    member_id         VARCHAR(255) PRIMARY KEY,           -- 정책 확인 후 VARCHAR 크기 재조정
    password          VARCHAR(255),                       -- 소셜 로그인 시 NULL
    email             VARCHAR(255) UNIQUE NOT NULL,       -- 소셜 로그인 시 member_id와 email 같음
    role              ENUM ('ROLE_USER', 'ROLE_ADMIN') DEFAULT 'ROLE_USER',
    creation_time     DATETIME                         DEFAULT NOW(),
    nickname          VARCHAR(255),
    profile_image_url VARCHAR(255),
    birth_date        DATE,
    gender            ENUM ('MALE', 'FEMALE'),            -- 추후 정책에 따라 Gender 추가 가능
    introduction      VARCHAR(255),                       -- 추후 재조정
    fitness_level     ENUM ('ADVANCED', 'BEGINNER'),
    companion_style   ENUM ('SMALL', 'GROUP'),
    fitness_eagerness ENUM ('EAGER', 'LAZY'),
    fitness_objective ENUM ('BULK_UP', 'RUNNING'),        -- 추후 ENUM 값 수정
    fitness_kind      ENUM ('HIGH_STRESS', 'FUNCTIONAL'), -- 추후 ENUM 값 수정
    deleted           BOOLEAN                          DEFAULT FALSE
) ENGINE = innodb;

CREATE TABLE community
(
    community_id   BIGINT AUTO_INCREMENT PRIMARY KEY,
    community_name VARCHAR(255),
    deleted        BOOLEAN DEFAULT FALSE
);

CREATE TABLE post
(
    post_id       BIGINT AUTO_INCREMENT PRIMARY KEY,
    community_id  BIGINT       NOT NULL,
    writer_id     VARCHAR(255) NOT NULL,
    content       VARCHAR(255) DEFAULT '',
    creation_time DATETIME     DEFAULT NOW(),
    last_modified DATETIME,
    view_count    BIGINT       DEFAULT 0,
    deleted       BOOLEAN      DEFAULT FALSE,
    FOREIGN KEY (community_id) REFERENCES community (community_id),
    FOREIGN KEY (writer_id) REFERENCES members (member_id)
);

CREATE TABLE comment
(
    comment_id    BIGINT AUTO_INCREMENT PRIMARY KEY,
    post_id       BIGINT       NOT NULL,
    writer_id     VARCHAR(255) NOT NULL,
    content       VARCHAR(255) DEFAULT '',
    creation_time DATETIME     DEFAULT NOW(),
    last_modified DATETIME,
    deleted       BOOLEAN      DEFAULT FALSE,
    FOREIGN KEY (post_id) REFERENCES post (post_id),
    FOREIGN KEY (writer_id) REFERENCES members (member_id)
);

CREATE TABLE chatroom
(
    chatroom_id   BIGINT AUTO_INCREMENT PRIMARY KEY,
    chatroom_name VARCHAR(255),
    creation_time DATETIME DEFAULT NOW()
);

CREATE TABLE chat_participation
(
    chat_participation_id BIGINT AUTO_INCREMENT PRIMARY KEY,
    chatroom_id           BIGINT       NOT NULL,
    participant_id        VARCHAR(255) NOT NULL,
    FOREIGN KEY (chatroom_id) REFERENCES chatroom (chatroom_id),
    FOREIGN KEY (participant_id) REFERENCES members (member_id)
);

CREATE TABLE chat_message
(
    chat_message_id BIGINT AUTO_INCREMENT PRIMARY KEY,
    chatroom_id     BIGINT       NOT NULL,
    sender_id       VARCHAR(255) NOT NULL,
    content         VARCHAR(255) DEFAULT '',
    creation_time   DATETIME     DEFAULT NOW(),
    FOREIGN KEY (chatroom_id) REFERENCES chatroom (chatroom_id),
    FOREIGN KEY (sender_id) REFERENCES members (member_id)
);
```