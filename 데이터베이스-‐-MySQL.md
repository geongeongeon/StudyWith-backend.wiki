  ```
  CREATE TABLE `member` (
    id BIGINT AUTO_INCREMENT PRIMARY KEY,
    in_id VARCHAR(255) NOT NULL UNIQUE,
    nickname VARCHAR(10) NOT NULL UNIQUE,
    email VARCHAR(255) NOT NULL,
    gender ENUM('M', 'F') NOT NULL,
    birth DATE NOT NULL,
    region VARCHAR(20) NOT NULL,
    profile_image VARCHAR(255) NOT NULL,
    bio VARCHAR(100) NOT NULL,
    account_type ENUM('GOOGLE', 'NAVER', 'KAKAO')	NOT NULL,
    `role` ENUM('ADMIN', 'MEMBER') NOT NULL DEFAULT 'MEMBER',
    is_active BOOLEAN NOT NULL DEFAULT TRUE,
    create_date DATETIME NOT NULL,
    modify_date DATETIME
  );

  CREATE TABLE `study` (
    id BIGINT AUTO_INCREMENT PRIMARY KEY,
    manager_id BIGINT NOT NULL,
    sub_manager_id BIGINT,
    title VARCHAR(20) NOT NULL UNIQUE,
    description	VARCHAR(255) NOT NULL,
    region VARCHAR(20) NOT NULL,
    thumbnail_image	VARCHAR(255) NOT NULL,
    is_recruit BOOLEAN NOT NULL DEFAULT TRUE,
    is_active	BOOLEAN	NOT NULL DEFAULT TRUE,
    create_date DATETIME NOT NULL,
    modify_date	DATETIME,
    FOREIGN KEY (manager_id) REFERENCES `member`(id) ON DELETE CASCADE,
    FOREIGN KEY (sub_manager_id) REFERENCES `member`(id) ON DELETE CASCADE
  );
  
  CREATE TABLE `study_member` (
    member_id BIGINT,
    study_id BIGINT,
    join_date DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
    PRIMARY KEY (member_id, study_id),
    FOREIGN KEY (member_id) REFERENCES `member`(id) ON DELETE CASCADE,
    FOREIGN KEY (study_id) REFERENCES `study`(id) ON DELETE CASCADE
  );
  
  CREATE TABLE `tag` (
    id BIGINT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(10) NOT NULL UNIQUE
  );
  
  CREATE TABLE `study_tag` (
    study_id BIGINT,
    tag_id BIGINT,
    PRIMARY KEY (study_id, tag_id),
    FOREIGN KEY (study_id) REFERENCES `study`(id),
    FOREIGN KEY (tag_id) REFERENCES `tag`(id)
  );
  
  CREATE TABLE `study_join_request` (
    member_id BIGINT,
    study_id BIGINT,
    request_date DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
    PRIMARY KEY (member_id, study_id),
    FOREIGN KEY (member_id) REFERENCES `member`(id),
    FOREIGN KEY (study_id) REFERENCES `study`(id)
  );
  
  CREATE TABLE `message` (
    id BIGINT AUTO_INCREMENT PRIMARY KEY,
    title VARCHAR(40) NOT NULL,
    content	VARCHAR(255) NOT NULL,
    sender_id BIGINT,
    receiver_id BIGINT NOT NULL,
    study_id BIGINT NOT NULL,
    send_date DATETIME NOT NULL,
    is_read BOOLEAN NOT NULL DEFAULT FALSE,
    FOREIGN KEY (sender_id) REFERENCES `member`(id) ON DELETE SET NULL,
    FOREIGN KEY (receiver_id) REFERENCES `member`(id) ON DELETE CASCADE,
    FOREIGN KEY (study_id) REFERENCES `study`(id) ON DELETE CASCADE
  );
  ```