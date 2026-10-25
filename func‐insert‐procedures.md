```sql
--classes
DROP PROCEDURE IF EXISTS insert_classes
CREATE PROCEDURE insert_classes()
BEGIN
    DECLARE i INT DEFAULT 0;
    WHILE i < 100 DO
        INSERT INTO classes (class_name, places)
        VALUES (
            CONCAT('Аудитория-', LPAD(FLOOR(RAND() * 900) + 100, 3, '0')),
            FLOOR(10 + RAND() * 41)  -- 10..50 мест
        );
        SET i = i + 1;
    END WHILE;
END
--student_groups
DROP PROCEDURE IF EXISTS insert_student_groups
CREATE PROCEDURE insert_student_groups()
BEGIN
    DECLARE i INT DEFAULT 0;
    DECLARE specialities VARCHAR(200) DEFAULT 'Информатика,Математика,Физика,Химия,Биология,Экономика,Лингвистика,История';
    WHILE i < 100 DO
        INSERT INTO student_groups (group_name, stud_count, speciality)
        VALUES (
            CONCAT('Группа-', LPAD(i + 1, 3, '0')),
            FLOOR(15 + RAND() * 16),  -- 15..30 студентов
            SUBSTRING_INDEX(SUBSTRING_INDEX(specialities, ',', FLOOR(1 + RAND() * 8)), ',', -1)
        );
        SET i = i + 1;
    END WHILE;
END
--teachers
DROP PROCEDURE IF EXISTS insert_teachers
CREATE PROCEDURE insert_teachers()
BEGIN
    DECLARE i INT DEFAULT 0;
    DECLARE first_names VARCHAR(200) DEFAULT 'Иван,Пётр,Сергей,Алексей,Дмитрий,Анна,Мария,Елена,Ольга,Татьяна';
    DECLARE last_names VARCHAR(200) DEFAULT 'Иванов,Петров,Сидоров,Смирнов,Кузнецов,Попова,Соколова,Лебедева,Козлов,Новиков';
    DECLARE fn VARCHAR(50);
    DECLARE ln VARCHAR(50);
    WHILE i < 100 DO
        SET fn = SUBSTRING_INDEX(SUBSTRING_INDEX(first_names, ',', FLOOR(1 + RAND() * 10)), ',', -1);
        SET ln = SUBSTRING_INDEX(SUBSTRING_INDEX(last_names, ',', FLOOR(1 + RAND() * 10)), ',', -1);
        INSERT INTO teachers (full_name, email, phone, created_at)
        VALUES (
            CONCAT(ln, ' ', fn, ' ', SUBSTRING(fn, 1, 1), '.'),
            CONCAT('teacher_', i + 1, '_', UNIX_TIMESTAMP(), '@academy.ru'),
            CONCAT('+79', LPAD(FLOOR(RAND() * 1000000000), 9, '0')),
            rand_date('2020-01-01', CURDATE())
        );
        SET i = i + 1;
    END WHILE;
END
--students
DROP PROCEDURE IF EXISTS insert_students
CREATE PROCEDURE insert_students()
BEGIN
    DECLARE i INT DEFAULT 0;
    DECLARE max_group INT DEFAULT 0;
    DECLARE rand_group INT;
    DECLARE first_names VARCHAR(200) DEFAULT 'Александр,Максим,Артём,Никита,Егор,Анастасия,Дарья,Виктория,Полина,Ксения';
    DECLARE last_names VARCHAR(200) DEFAULT 'Соколов,Морозов,Волков,Зайцев,Павлов,Семёнова,Голубева,Виноградова,Богданова,Воробьёва';
    
    SELECT IFNULL(MAX(id), 1) INTO max_group FROM student_groups;
    
    WHILE i < 100 DO
        SET rand_group = FLOOR(1 + RAND() * max_group);
        INSERT INTO students (full_name, email, phone, student_group_id, birthday_date, created_at)
        VALUES (
            CONCAT(
                SUBSTRING_INDEX(SUBSTRING_INDEX(last_names, ',', FLOOR(1 + RAND() * 10)), ',', -1), ' ',
                SUBSTRING_INDEX(SUBSTRING_INDEX(first_names, ',', FLOOR(1 + RAND() * 10)), ',', -1)
            ),
            CONCAT('student_', i + 1, '_', UNIX_TIMESTAMP(), '@mail.ru'),
            CONCAT('+79', LPAD(FLOOR(RAND() * 1000000000), 9, '0')),
            rand_group,
            rand_date('2000-01-01', '2007-12-31'),
            rand_date('2024-01-01', CURDATE())
        );
        SET i = i + 1;
    END WHILE;
END
--subjects
DROP PROCEDURE IF EXISTS insert_subjects
CREATE PROCEDURE insert_subjects()
BEGIN
    DECLARE i INT DEFAULT 0;
    DECLARE max_teacher INT DEFAULT 0;
    DECLARE rand_teacher INT;
    DECLARE sub_names VARCHAR(300) DEFAULT 'Математика,Физика,Информатика,Химия,Биология,История,Экономика,Лингвистика,Статистика,Алгоритмы';
    
    SELECT IFNULL(MAX(id), 1) INTO max_teacher FROM teachers;
    
    WHILE i < 100 DO
        SET rand_teacher = FLOOR(1 + RAND() * max_teacher);
        INSERT INTO subjects (sub_name, hours, teacher_id)
        VALUES (
            CONCAT(
                SUBSTRING_INDEX(SUBSTRING_INDEX(sub_names, ',', FLOOR(1 + RAND() * 10)), ',', -1),
                '-', i + 1
            ),
            FLOOR(30 + RAND() * 121),  -- 30..150 часов
            rand_teacher
        );
        SET i = i + 1;
    END WHILE;
END
--lessons
DROP PROCEDURE IF EXISTS insert_lessons
CREATE PROCEDURE insert_lessons()
BEGIN
    DECLARE i INT DEFAULT 0;
    DECLARE max_subject INT DEFAULT 0;
    DECLARE max_group INT DEFAULT 0;
    DECLARE max_teacher INT DEFAULT 0;
    
    SELECT IFNULL(MAX(id), 1) INTO max_subject FROM subjects;
    SELECT IFNULL(MAX(id), 1) INTO max_group FROM student_groups;
    SELECT IFNULL(MAX(id), 1) INTO max_teacher FROM teachers;
    
    WHILE i < 100 DO
        INSERT INTO lessons (theme_name, stud_count, subject_id, stud_group_id, teacher_id, date_at)
        VALUES (
            CONCAT('Тема-', i + 1, ' (', rand_string(5), ')'),
            FLOOR(10 + RAND() * 21),
            FLOOR(1 + RAND() * max_subject),
            FLOOR(1 + RAND() * max_group),
            FLOOR(1 + RAND() * max_teacher),
            TIMESTAMP(rand_date('2025-09-01', '2026-06-30'), MAKETIME(FLOOR(8 + RAND() * 10), 0, 0))
        );
        SET i = i + 1;
    END WHILE;
END
--student_grades
DROP PROCEDURE IF EXISTS insert_student_grades
CREATE PROCEDURE insert_student_grades()
BEGIN
    DECLARE i INT DEFAULT 0;
    DECLARE max_teacher INT DEFAULT 0;
    DECLARE max_student INT DEFAULT 0;
    DECLARE max_subject INT DEFAULT 0;
    DECLARE max_lesson INT DEFAULT 0;
    
    SELECT IFNULL(MAX(id), 1) INTO max_teacher FROM teachers;
    SELECT IFNULL(MAX(id), 1) INTO max_student FROM students;
    SELECT IFNULL(MAX(id), 1) INTO max_subject FROM subjects;
    SELECT IFNULL(MAX(id), 1) INTO max_lesson FROM lessons;
    
    WHILE i < 100 DO
        INSERT INTO student_grades (value_grade, teacher_id, student_id, subject_id, lesson_id, created_at)
        VALUES (
            FLOOR(2 + RAND() * 4),  -- оценки 2..5
            FLOOR(1 + RAND() * max_teacher),
            FLOOR(1 + RAND() * max_student),
            FLOOR(1 + RAND() * max_subject),
            FLOOR(1 + RAND() * max_lesson),
            TIMESTAMP(rand_date('2025-09-01', CURDATE()), MAKETIME(FLOOR(8 + RAND() * 10), FLOOR(RAND() * 60), 0))
        );
        SET i = i + 1;
    END WHILE;
END
--shedules

DROP PROCEDURE IF EXISTS insert_shedules
CREATE PROCEDURE insert_shedules()
BEGIN
    DECLARE i INT DEFAULT 0;
    DECLARE max_lesson INT DEFAULT 0;
    DECLARE start_date DATE DEFAULT '2026-01-01';
    DECLARE l1, l2, l3, l4, l5, l6, l7, l8 INT DEFAULT NULL;
    
    SELECT IFNULL(MAX(id), 0) INTO max_lesson FROM lessons;
    
    WHILE i < 100 DO
        SET l1 = IF(max_lesson >= 1, FLOOR(1 + RAND() * max_lesson), NULL);
        SET l2 = IF(max_lesson >= 2, FLOOR(1 + RAND() * max_lesson), NULL);
        SET l3 = IF(max_lesson >= 3, FLOOR(1 + RAND() * max_lesson), NULL);
        SET l4 = IF(max_lesson >= 4, FLOOR(1 + RAND() * max_lesson), NULL);
        SET l5 = IF(max_lesson >= 5, FLOOR(1 + RAND() * max_lesson), NULL);
        SET l6 = IF(max_lesson >= 6, FLOOR(1 + RAND() * max_lesson), NULL);
        SET l7 = IF(max_lesson >= 7, FLOOR(1 + RAND() * max_lesson), NULL);
        SET l8 = IF(max_lesson >= 8, FLOOR(1 + RAND() * max_lesson), NULL);
        
        INSERT INTO shedules (date_day, lesson_1_id, lesson_2_id, lesson_3_id, lesson_4_id,
                              lesson_5_id, lesson_6_id, lesson_7_id, lesson_8_id, created_at)
        VALUES (
            DATE_ADD(start_date, INTERVAL i DAY),
            l1, l2, l3, l4, l5, l6, l7, l8,
            CURDATE()
        );
        SET i = i + 1;
    END WHILE;
END$$

```