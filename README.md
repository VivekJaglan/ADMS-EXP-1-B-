-- Disable FK checks to drop tables in any order
SET FOREIGN_KEY_CHECKS = 0;

DROP TABLE IF EXISTS Courses;
DROP TABLE IF EXISTS Employees; -- agar hai to hata dega
DROP TABLE IF EXISTS Departments;

SET FOREIGN_KEY_CHECKS = 1;

-- Create Departments table
CREATE TABLE Departments (
    dept_id INT NOT NULL,
    dept_name VARCHAR(50) UNIQUE NOT NULL,
    PRIMARY KEY (dept_id)
) ENGINE=InnoDB;

-- Create Courses table with EXACT matching dept_id definition
CREATE TABLE Courses (
    course_id INT NOT NULL,
    course_name VARCHAR(100) NOT NULL,
    dept_id INT NOT NULL,
    PRIMARY KEY (course_id),
    CONSTRAINT fk_course_dept FOREIGN KEY (dept_id)
        REFERENCES Departments(dept_id)
        ON DELETE CASCADE
        ON UPDATE CASCADE
) ENGINE=InnoDB;

-- Insert sample data
INSERT INTO Departments (dept_id, dept_name) VALUES
(1, 'Computer Science'),
(2, 'Electrical'),
(3, 'Mechanical'),
(4, 'Civil'),
(5, 'Electronics');

INSERT INTO Courses (course_id, course_name, dept_id) VALUES
(101, 'DBMS', 1),
(102, 'Operating Systems', 1),
(111, 'Artificial Intelligence', 1),
(103, 'Power Systems', 2),
(104, 'Digital Circuits', 2),
(105, 'Thermodynamics', 3),
(106, 'Fluid Mechanics', 3),
(107, 'Structural Engineering', 4),
(108, 'Surveying', 4),
(109, 'Embedded Systems', 5),
(110, 'VLSI Design', 5);

-- Final query
SELECT dept_name
FROM Departments
WHERE dept_id IN (
    SELECT dept_id
    FROM Courses
    GROUP BY dept_id
    HAVING COUNT(*) > 2
);
