## 1.1 Background

Academic success prediction is a very common problem in education systems.Previous research indicates that lifestyle factors and study habits are strong predictors of academic outcomes. Therefore, the aim of this study is to predict students who are at risk of low academic performance and raise awareness for providing timely support such as tutoring, counseling, or academic planning.

## 1.2 Dataset Description

The dataset _**student_habits_performance.csv**_ is used and it contains:

- 1000 rows each representing a student
- 16 columns as features, including:

> - Academic habits
> - Distractions
> - Lifestyle
> - Demographics
> - Environmental factors

## 1.3 Variables

- Academic:

| Variable               | Description                          |
|------------------------|--------------------------------------|
| study_hours_per_day    | Average number of hours studied per day |
| attendance_percentage  | Class attendance rate                |


- Distractions:

| Variable               | Description                                  |
|------------------------|----------------------------------------------|
| social_media_hours     | Daily time spent on social media             |
| netflix_hours          | Daily time spent on streaming/video services |



- Lifestyle:

| Variable               | Description                        |
|------------------------|------------------------------------|
| sleep_hours            | Average daily sleep duration       |
| diet_quality           | Quality of diet (Poor, Fair, Good) |
| exercise_frequency     | Weekly exercise frequency          |
| mental_health_rating   | Self-reported mental well-being    |




- Demographic:

| Variable | Description                 |
|----------|-----------------------------|
| age      | Student age (17–24)         |
| gender   | Gender identity             |



- Environmental Factors:

| Variable                     | Description                                           |
|------------------------------|-------------------------------------------------------|
| part_time_job                | Whether the student has a part-time job (Yes/No)     |
| parental_education_level     | Parent education level (None, High School, Bachelor, Master) |
| internet_quality             | Quality of home internet (Poor, Average, Good)       |
| extracurricular_participation| Participation in extracurricular activities (Yes/No) |



- Others:

| Variable   | Description                      |
|------------|----------------------------------|
| student_id | Unique identifier per student    |
| exam_score | Final exam score (target variable) |


## 1.4 Hypotheses

Students’ habits and life quality directly affect their exam success. Therefore, students’ exam performance can be predicted from behavioral data. Specifically,

**H1**: Students who study more hours per day tend to achieve higher exam scores.

**H2**: Higher screen time (social media + Netflix) is negatively associated with exam performance.

**H3**: Environmental factors such as part-time job and internet quality influence performance indirectly by affecting habits.



## 1.5 Objectives

- Obtain a model that can predict academic success of a student.
- Identify dominant contributors to academic success.
- Evaluate model performance using MAE/RMSE and compare multiple regression algorithms.
- Construct a simple risk flag for awareness of low-performing students.

