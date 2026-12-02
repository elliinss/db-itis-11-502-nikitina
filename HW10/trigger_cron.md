## 1. Триггеры

### 1.1. BEFORE INSERT (Row-level) - Валидация данных
*Триггер проверяет, что оценка находится в диапазоне от 1 до 5, до того как строка будет вставлена.*
```sql
CREATE OR REPLACE FUNCTION check_grade_range()
RETURNS TRIGGER AS $$
BEGIN
    IF NEW.grade_value < 1 OR NEW.grade_value > 5 THEN
        RAISE EXCEPTION 'Оценка должна быть от 1 до 5!';
    END IF;
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trg_before_insert_grade
BEFORE INSERT ON Grades
FOR EACH ROW
EXECUTE FUNCTION check_grade_range();

-- Проверка (ошибка):
INSERT INTO Grades (grade_id, student_id, course_id, grade_value, date) 
VALUES (999, 1, 1, 10, '2024-01-01');
```
Создания триггера — <img width="978" height="728" alt="image" src="https://github.com/user-attachments/assets/cda98d51-ea82-437a-995b-1bd8944ff086" />


Ошибка при вставке - <img width="1057" height="758" alt="image" src="https://github.com/user-attachments/assets/6ccc4e36-456a-4e4f-9620-86e14fb4f522" />



### 1.2. BEFORE INSERT (Statement-level) - Логирование попытки вставки
*Срабатывает один раз на весь запрос, не проверяет строки.*
```sql
CREATE OR REPLACE FUNCTION log_insert_attempt()
RETURNS TRIGGER AS $$
BEGIN
    RAISE NOTICE 'Была попытка добавить новую запись в таблицу Grades';
    RETURN NULL;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trg_before_insert_statement
BEFORE INSERT ON Grades
FOR EACH STATEMENT
EXECUTE FUNCTION log_insert_attempt();

-- Проверка (выведет сообщение):
INSERT INTO Grades (grade_id, student_id, course_id, grade_value, date) 
VALUES (1000, 1, 1, 4, '2024-01-02');
```
Создание - <img width="727" height="533" alt="image" src="https://github.com/user-attachments/assets/ccf607ce-64ea-4603-a4a4-eef52fbb4e1b" />

Проверка - <img width="723" height="516" alt="image" src="https://github.com/user-attachments/assets/a94f3e4a-e9cc-452f-99ed-60561a3569e3" />


### 1.3. AFTER INSERT (Row-level) - Обновление связанной таблицы
*После вставки оценки обновляем количество оценок в таблице Courses.*
```sql

CREATE OR REPLACE FUNCTION update_course_grade_count()
RETURNS TRIGGER AS $$
BEGIN
    UPDATE Courses SET total_grades = total_grades + 1 WHERE course_id = NEW.course_id;
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trg_after_insert_grade
AFTER INSERT ON Grades
FOR EACH ROW
EXECUTE FUNCTION update_course_grade_count();

-- Проверка:
SELECT total_grades FROM Courses WHERE course_id = 1; -- Допустим, 0
INSERT INTO Grades (grade_id, student_id, course_id, grade_value, date) 
VALUES (1001, 2, 1, 5, '2024-01-03');
SELECT total_grades FROM Courses WHERE course_id = 1; -- Стало 1
```
Создание - <img width="819" height="523" alt="image" src="https://github.com/user-attachments/assets/94e3e146-8515-488d-95e2-e607ad21d82d" />

Проверка - <img width="820" height="535" alt="image" src="https://github.com/user-attachments/assets/791e7328-0849-481d-82b8-de3520978105" />


### 1.4. AFTER INSERT (Statement-level) - Аудит
*Срабатывает один раз и записывает факт вставки в журнал.*
```sql
CREATE TABLE IF NOT EXISTS AuditLog (
    log_id SERIAL PRIMARY KEY,
    action VARCHAR(100),
    log_time TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE OR REPLACE FUNCTION audit_insert_grades()
RETURNS TRIGGER AS $$
BEGIN
    INSERT INTO AuditLog (action) VALUES ('Добавлены новые оценки');
    RETURN NULL;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trg_after_insert_audit
AFTER INSERT ON Grades
FOR EACH STATEMENT
EXECUTE FUNCTION audit_insert_grades();

-- Проверка:
INSERT INTO Grades (grade_id, student_id, course_id, grade_value, date) 
VALUES (1002, 3, 2, 4, '2024-01-04');
SELECT * FROM AuditLog;
```
Создание - <img width="659" height="492" alt="image" src="https://github.com/user-attachments/assets/ef2166fd-0a9c-473b-ab11-7dca459e2bef" />

Проверка - <img width="753" height="531" alt="image" src="https://github.com/user-attachments/assets/4fd631fc-2539-442d-a93b-f147d86ec6ab" />



### 1.5. BEFORE UPDATE (Row-level) - Использование OLD и NEW
*Запрещаем понижать оценку (если новая меньше старой).*
```sql
CREATE OR REPLACE FUNCTION prevent_grade_downgrade()
RETURNS TRIGGER AS $$
BEGIN
    IF NEW.grade_value < OLD.grade_value THEN
        RAISE EXCEPTION 'Нельзя понижать оценку! Было %, стало %', OLD.grade_value, NEW.grade_value;
    END IF;
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trg_before_update_grade
BEFORE UPDATE ON Grades
FOR EACH ROW
EXECUTE FUNCTION prevent_grade_downgrade();

-- Проверка (ошибка, так как пытаемся понизить с 5 до 3):
UPDATE Grades SET grade_value = 3 WHERE grade_id = 1001;
```
Создание - <img width="830" height="479" alt="image" src="https://github.com/user-attachments/assets/349d3d30-f6a5-443e-af57-fd6f0c0936a2" />

Проверка - <img width="663" height="507" alt="image" src="https://github.com/user-attachments/assets/2edd5715-5a22-4d16-99e7-c8b67e4d106b" />


### 1.6. AFTER UPDATE (Statement-level) - Логирование
*Срабатывает после массового обновления.*
```sql
CREATE OR REPLACE FUNCTION log_update_statement()
RETURNS TRIGGER AS $$
BEGIN
    RAISE NOTICE 'Произошло обновление таблицы Grades';
    RETURN NULL;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trg_after_update_statement
AFTER UPDATE ON Grades
FOR EACH STATEMENT
EXECUTE FUNCTION log_update_statement();

-- Проверка (ошибка):
UPDATE Grades SET grade_value = 4 WHERE grade_id = 1;
```
Создание - <img width="572" height="494" alt="image" src="https://github.com/user-attachments/assets/d79cef7a-2af8-4bfb-819f-5580faebe7a0" />

Проверка - <img width="628" height="552" alt="image" src="https://github.com/user-attachments/assets/fe795409-1826-437c-b561-b9891235bf57" />



---

## 2. Отображение списка триггеров

**Что хотим получить:** Список всех созданных триггеров.
```sql
SELECT 
    event_object_table AS table_name,
    trigger_name,
    event_manipulation AS event,
    action_timing AS timing
FROM information_schema.triggers
ORDER BY table_name, trigger_name;
```
Результат выполнения запроса — <img width="1242" height="1280" alt="image" src="https://github.com/user-attachments/assets/303d5f57-97dc-400c-aed8-dbf55ff497b5" />


---

## 3. Кроны (Cron)

### 3.1. Крон для очистки старых логов (каждый день в полночь)
```sql
SELECT cron.schedule(
    'clear_old_logs',
    '0 0 * * *',
    $$DELETE FROM AuditLog WHERE log_time < NOW() - INTERVAL '30 days'$$
);
```

### 3.2. Крон для обновления статистики (каждый час)
```sql
SELECT cron.schedule(
    'update_stats',
    '0 * * * *',
    $$UPDATE Courses SET total_grades = (SELECT COUNT(*) FROM Grades WHERE course_id = Courses.course_id)$$
);
```

### 3.3. Крон для вывода сообщения (каждую минуту)
```sql
SELECT cron.schedule(
    'notice_every_minute',
    '* * * * *',
    $$DO $$ BEGIN RAISE NOTICE 'Крон работает!'; END $$;$$
);
```

### 3.4. Запрос на просмотр выполнения кронов
**Что хотим получить:** Журнал выполнения заданий.
```sql
SELECT * FROM cron.job_run_details ORDER BY start_time DESC;
```

### 3.5. Запрос на просмотр всех кронов
**Что хотим получить:** Список всех запланированных заданий.
```sql
SELECT * FROM cron.job;
```
