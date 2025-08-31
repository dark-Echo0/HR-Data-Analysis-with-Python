# HR Data Analysis with Python
## Business Requirement
### There are multiple questions given to answer with Python:
1. What is the distribution of Employee Status (Active, Resigned, Retired, Terminated) ?
2. What is the distribution of work modes (On-site, Remote) ?
3. How many employees are there in each department ?
4. What is the average salary by Department ?
5. Which job title has the highest average salary ?
6. What is the average salary in different Departments based on Job Title ?
7. How many employees Resigned & Terminated in each department ?
8. How does salary vary with years of experience ?
9. What is the average performance rating by department ?
10. Which Country have the highest concentration of employees ?
11. Is there a correlation between performance rating and salary ?
12. How has the number of hires changed over time (per year) ?
13. Compare salaries of Remote vs. On-site employees — is there a significant difference ?
14. Find the top 10 employees with the highest salary in each department.
15. Identify departments with the highest attrition rate (Resigned %).

### Import Libraries


```python
import pandas as pd
import matplotlib.pyplot as plt
%matplotlib inline
import seaborn as sns
```

### Import raw data


```python
df = pd.read_csv(r"C:\Users\ojoar\Desktop\data_set\hr_dataset\HR_Data_MNC_Data Science Lovers.csv")
```

### Sample data


```python
df.head(20)
```




<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>Unnamed: 0</th>
      <th>Employee_ID</th>
      <th>Full_Name</th>
      <th>Department</th>
      <th>Job_Title</th>
      <th>Hire_Date</th>
      <th>Location</th>
      <th>Performance_Rating</th>
      <th>Experience_Years</th>
      <th>Status</th>
      <th>Work_Mode</th>
      <th>Salary_INR</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>0</td>
      <td>EMP0000001</td>
      <td>Joshua Nguyen</td>
      <td>IT</td>
      <td>Software Engineer</td>
      <td>2011-08-10</td>
      <td>Isaacland, Denmark</td>
      <td>5</td>
      <td>14</td>
      <td>Resigned</td>
      <td>On-site</td>
      <td>1585363</td>
    </tr>
    <tr>
      <th>1</th>
      <td>1</td>
      <td>EMP0000002</td>
      <td>Julie Williams</td>
      <td>Marketing</td>
      <td>SEO Specialist</td>
      <td>2018-03-02</td>
      <td>Anthonyside, Costa Rica</td>
      <td>2</td>
      <td>7</td>
      <td>Active</td>
      <td>On-site</td>
      <td>847686</td>
    </tr>
    <tr>
      <th>2</th>
      <td>2</td>
      <td>EMP0000003</td>
      <td>Alyssa Martinez</td>
      <td>HR</td>
      <td>HR Manager</td>
      <td>2023-03-20</td>
      <td>Port Christinaport, Saudi Arabia</td>
      <td>1</td>
      <td>2</td>
      <td>Active</td>
      <td>On-site</td>
      <td>1430084</td>
    </tr>
    <tr>
      <th>3</th>
      <td>3</td>
      <td>EMP0000004</td>
      <td>Nicholas Valdez</td>
      <td>IT</td>
      <td>Software Engineer</td>
      <td>2023-10-12</td>
      <td>Port Shelbychester, Antigua and Barbuda</td>
      <td>1</td>
      <td>1</td>
      <td>Active</td>
      <td>On-site</td>
      <td>990689</td>
    </tr>
    <tr>
      <th>4</th>
      <td>4</td>
      <td>EMP0000005</td>
      <td>Joel Hendricks</td>
      <td>Operations</td>
      <td>Logistics Coordinator</td>
      <td>2024-12-09</td>
      <td>Lake Kimberly, Palestinian Territory</td>
      <td>5</td>
      <td>0</td>
      <td>Active</td>
      <td>On-site</td>
      <td>535082</td>
    </tr>
    <tr>
      <th>5</th>
      <td>5</td>
      <td>EMP0000006</td>
      <td>Jason Gardner</td>
      <td>Operations</td>
      <td>Logistics Coordinator</td>
      <td>2021-02-23</td>
      <td>Zimmermanstad, Bulgaria</td>
      <td>5</td>
      <td>4</td>
      <td>Active</td>
      <td>On-site</td>
      <td>641393</td>
    </tr>
    <tr>
      <th>6</th>
      <td>6</td>
      <td>EMP0000007</td>
      <td>Julie Wright</td>
      <td>Finance</td>
      <td>Finance Manager</td>
      <td>2016-04-04</td>
      <td>Karenfort, South Africa</td>
      <td>2</td>
      <td>9</td>
      <td>Active</td>
      <td>On-site</td>
      <td>1383891</td>
    </tr>
    <tr>
      <th>7</th>
      <td>7</td>
      <td>EMP0000008</td>
      <td>Scott Wilson</td>
      <td>Sales</td>
      <td>Account Manager</td>
      <td>2020-04-04</td>
      <td>Moniqueview, British Virgin Islands</td>
      <td>2</td>
      <td>5</td>
      <td>Active</td>
      <td>Remote</td>
      <td>423091</td>
    </tr>
    <tr>
      <th>8</th>
      <td>8</td>
      <td>EMP0000009</td>
      <td>Cathy Thompson</td>
      <td>Finance</td>
      <td>Financial Analyst</td>
      <td>2018-05-29</td>
      <td>South Catherine, Belize</td>
      <td>4</td>
      <td>7</td>
      <td>Resigned</td>
      <td>Remote</td>
      <td>1138452</td>
    </tr>
    <tr>
      <th>9</th>
      <td>9</td>
      <td>EMP0000010</td>
      <td>Maria Yu MD</td>
      <td>IT</td>
      <td>Software Engineer</td>
      <td>2015-10-08</td>
      <td>Brownport, Yemen</td>
      <td>4</td>
      <td>9</td>
      <td>Active</td>
      <td>Remote</td>
      <td>1543102</td>
    </tr>
    <tr>
      <th>10</th>
      <td>10</td>
      <td>EMP0000011</td>
      <td>Jordan Haynes</td>
      <td>Sales</td>
      <td>Sales Executive</td>
      <td>2018-10-27</td>
      <td>Lake Katherineland, Gambia</td>
      <td>1</td>
      <td>6</td>
      <td>Active</td>
      <td>On-site</td>
      <td>617992</td>
    </tr>
    <tr>
      <th>11</th>
      <td>11</td>
      <td>EMP0000012</td>
      <td>Kevin Lowe</td>
      <td>Sales</td>
      <td>Account Manager</td>
      <td>2024-07-02</td>
      <td>East Kent, Qatar</td>
      <td>3</td>
      <td>1</td>
      <td>Resigned</td>
      <td>On-site</td>
      <td>1111759</td>
    </tr>
    <tr>
      <th>12</th>
      <td>12</td>
      <td>EMP0000013</td>
      <td>Glen Miller</td>
      <td>Operations</td>
      <td>Operations Executive</td>
      <td>2011-05-03</td>
      <td>Coreybury, Libyan Arab Jamahiriya</td>
      <td>3</td>
      <td>14</td>
      <td>Active</td>
      <td>On-site</td>
      <td>512635</td>
    </tr>
    <tr>
      <th>13</th>
      <td>13</td>
      <td>EMP0000014</td>
      <td>Roberto Nguyen</td>
      <td>HR</td>
      <td>HR Executive</td>
      <td>2020-08-24</td>
      <td>South Sandraview, India</td>
      <td>4</td>
      <td>4</td>
      <td>Active</td>
      <td>On-site</td>
      <td>572479</td>
    </tr>
    <tr>
      <th>14</th>
      <td>14</td>
      <td>EMP0000015</td>
      <td>Megan Hernandez</td>
      <td>Sales</td>
      <td>Account Manager</td>
      <td>2016-01-14</td>
      <td>New Royberg, Thailand</td>
      <td>5</td>
      <td>9</td>
      <td>Active</td>
      <td>Remote</td>
      <td>1158764</td>
    </tr>
    <tr>
      <th>15</th>
      <td>15</td>
      <td>EMP0000016</td>
      <td>Julie Marshall</td>
      <td>Marketing</td>
      <td>SEO Specialist</td>
      <td>2021-07-19</td>
      <td>Port Phillip, Poland</td>
      <td>5</td>
      <td>4</td>
      <td>Active</td>
      <td>On-site</td>
      <td>602022</td>
    </tr>
    <tr>
      <th>16</th>
      <td>16</td>
      <td>EMP0000017</td>
      <td>Robert Martin</td>
      <td>Operations</td>
      <td>Logistics Coordinator</td>
      <td>2025-05-13</td>
      <td>Laurahaven, Afghanistan</td>
      <td>3</td>
      <td>0</td>
      <td>Resigned</td>
      <td>On-site</td>
      <td>859025</td>
    </tr>
    <tr>
      <th>17</th>
      <td>17</td>
      <td>EMP0000018</td>
      <td>Mark Rodriguez</td>
      <td>Sales</td>
      <td>Sales Director</td>
      <td>2016-09-17</td>
      <td>Maryshire, Botswana</td>
      <td>3</td>
      <td>8</td>
      <td>Active</td>
      <td>Remote</td>
      <td>508563</td>
    </tr>
    <tr>
      <th>18</th>
      <td>18</td>
      <td>EMP0000019</td>
      <td>Samuel Ferguson</td>
      <td>IT</td>
      <td>DevOps Engineer</td>
      <td>2025-04-05</td>
      <td>Matthewsville, Ghana</td>
      <td>2</td>
      <td>0</td>
      <td>Active</td>
      <td>On-site</td>
      <td>631273</td>
    </tr>
    <tr>
      <th>19</th>
      <td>19</td>
      <td>EMP0000020</td>
      <td>Donald Hoffman</td>
      <td>Marketing</td>
      <td>Content Strategist</td>
      <td>2022-04-01</td>
      <td>South James, New Zealand</td>
      <td>3</td>
      <td>3</td>
      <td>Resigned</td>
      <td>On-site</td>
      <td>965154</td>
    </tr>
  </tbody>
</table>
</div>



### Field Information


```python
df.info()
```

    <class 'pandas.core.frame.DataFrame'>
    RangeIndex: 2000000 entries, 0 to 1999999
    Data columns (total 12 columns):
     #   Column              Dtype 
    ---  ------              ----- 
     0   Unnamed: 0          int64 
     1   Employee_ID         object
     2   Full_Name           object
     3   Department          object
     4   Job_Title           object
     5   Hire_Date           object
     6   Location            object
     7   Performance_Rating  int64 
     8   Experience_Years    int64 
     9   Status              object
     10  Work_Mode           object
     11  Salary_INR          int64 
    dtypes: int64(4), object(8)
    memory usage: 183.1+ MB
    

### Cleaning Data


```python
# Removing unwanted column from data frame
df.drop('Unnamed: 0', axis=1, inplace=True)
```


```python
df.head()
```




<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>Employee_ID</th>
      <th>Full_Name</th>
      <th>Department</th>
      <th>Job_Title</th>
      <th>Hire_Date</th>
      <th>Location</th>
      <th>Performance_Rating</th>
      <th>Experience_Years</th>
      <th>Status</th>
      <th>Work_Mode</th>
      <th>Salary_INR</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>EMP0000001</td>
      <td>Joshua Nguyen</td>
      <td>IT</td>
      <td>Software Engineer</td>
      <td>2011-08-10</td>
      <td>Isaacland, Denmark</td>
      <td>5</td>
      <td>14</td>
      <td>Resigned</td>
      <td>On-site</td>
      <td>1585363</td>
    </tr>
    <tr>
      <th>1</th>
      <td>EMP0000002</td>
      <td>Julie Williams</td>
      <td>Marketing</td>
      <td>SEO Specialist</td>
      <td>2018-03-02</td>
      <td>Anthonyside, Costa Rica</td>
      <td>2</td>
      <td>7</td>
      <td>Active</td>
      <td>On-site</td>
      <td>847686</td>
    </tr>
    <tr>
      <th>2</th>
      <td>EMP0000003</td>
      <td>Alyssa Martinez</td>
      <td>HR</td>
      <td>HR Manager</td>
      <td>2023-03-20</td>
      <td>Port Christinaport, Saudi Arabia</td>
      <td>1</td>
      <td>2</td>
      <td>Active</td>
      <td>On-site</td>
      <td>1430084</td>
    </tr>
    <tr>
      <th>3</th>
      <td>EMP0000004</td>
      <td>Nicholas Valdez</td>
      <td>IT</td>
      <td>Software Engineer</td>
      <td>2023-10-12</td>
      <td>Port Shelbychester, Antigua and Barbuda</td>
      <td>1</td>
      <td>1</td>
      <td>Active</td>
      <td>On-site</td>
      <td>990689</td>
    </tr>
    <tr>
      <th>4</th>
      <td>EMP0000005</td>
      <td>Joel Hendricks</td>
      <td>Operations</td>
      <td>Logistics Coordinator</td>
      <td>2024-12-09</td>
      <td>Lake Kimberly, Palestinian Territory</td>
      <td>5</td>
      <td>0</td>
      <td>Active</td>
      <td>On-site</td>
      <td>535082</td>
    </tr>
  </tbody>
</table>
</div>




```python
# Change the data type of Date Column
df['Hire_Date'] = pd.to_datetime(df['Hire_Date'])
```


```python
df.head()
```




<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>Employee_ID</th>
      <th>Full_Name</th>
      <th>Department</th>
      <th>Job_Title</th>
      <th>Hire_Date</th>
      <th>Location</th>
      <th>Performance_Rating</th>
      <th>Experience_Years</th>
      <th>Status</th>
      <th>Work_Mode</th>
      <th>Salary_INR</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>EMP0000001</td>
      <td>Joshua Nguyen</td>
      <td>IT</td>
      <td>Software Engineer</td>
      <td>2011-08-10</td>
      <td>Isaacland, Denmark</td>
      <td>5</td>
      <td>14</td>
      <td>Resigned</td>
      <td>On-site</td>
      <td>1585363</td>
    </tr>
    <tr>
      <th>1</th>
      <td>EMP0000002</td>
      <td>Julie Williams</td>
      <td>Marketing</td>
      <td>SEO Specialist</td>
      <td>2018-03-02</td>
      <td>Anthonyside, Costa Rica</td>
      <td>2</td>
      <td>7</td>
      <td>Active</td>
      <td>On-site</td>
      <td>847686</td>
    </tr>
    <tr>
      <th>2</th>
      <td>EMP0000003</td>
      <td>Alyssa Martinez</td>
      <td>HR</td>
      <td>HR Manager</td>
      <td>2023-03-20</td>
      <td>Port Christinaport, Saudi Arabia</td>
      <td>1</td>
      <td>2</td>
      <td>Active</td>
      <td>On-site</td>
      <td>1430084</td>
    </tr>
    <tr>
      <th>3</th>
      <td>EMP0000004</td>
      <td>Nicholas Valdez</td>
      <td>IT</td>
      <td>Software Engineer</td>
      <td>2023-10-12</td>
      <td>Port Shelbychester, Antigua and Barbuda</td>
      <td>1</td>
      <td>1</td>
      <td>Active</td>
      <td>On-site</td>
      <td>990689</td>
    </tr>
    <tr>
      <th>4</th>
      <td>EMP0000005</td>
      <td>Joel Hendricks</td>
      <td>Operations</td>
      <td>Logistics Coordinator</td>
      <td>2024-12-09</td>
      <td>Lake Kimberly, Palestinian Territory</td>
      <td>5</td>
      <td>0</td>
      <td>Active</td>
      <td>On-site</td>
      <td>535082</td>
    </tr>
  </tbody>
</table>
</div>




```python
# Get the category or unique value of the 'Performance_Rating' column
df['Performance_Rating'].unique()
```




    array([5, 2, 1, 4, 3])




```python
#Count the values of each category 
df['Performance_Rating'].value_counts()
```




    Performance_Rating
    4    400529
    2    400174
    3    399814
    1    399756
    5    399727
    Name: count, dtype: int64




```python
#Get the average of 'Performance_Rating' column
performace_rating = df['Performance_Rating'].mean()
print(f"Average Performance Rating is {performace_rating:.0f}")
```

    Average Performance Rating is 3
    


```python
## Get the number of unique value of the 'Experience_Years' column
df['Experience_Years'].nunique()
```




    16



### A number of people who work in years


```python
df['Experience_Years'].value_counts()
```




    Experience_Years
    3     200522
    2     199924
    4     199866
    1     199162
    0     198775
    6     160410
    9     160223
    8     160212
    5     160112
    7     159005
    10     41209
    13     40149
    11     40146
    14     40005
    12     39709
    15       571
    Name: count, dtype: int64




```python
sns.countplot(x = 'Experience_Years', data = df)

plt.show()
```


    
![png](output_20_0.png)
    



```python
#Consider the columns having data_type 'Object' only

df.select_dtypes(include = 'object')
```




<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>Employee_ID</th>
      <th>Full_Name</th>
      <th>Department</th>
      <th>Job_Title</th>
      <th>Location</th>
      <th>Status</th>
      <th>Work_Mode</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>EMP0000001</td>
      <td>Joshua Nguyen</td>
      <td>IT</td>
      <td>Software Engineer</td>
      <td>Isaacland, Denmark</td>
      <td>Resigned</td>
      <td>On-site</td>
    </tr>
    <tr>
      <th>1</th>
      <td>EMP0000002</td>
      <td>Julie Williams</td>
      <td>Marketing</td>
      <td>SEO Specialist</td>
      <td>Anthonyside, Costa Rica</td>
      <td>Active</td>
      <td>On-site</td>
    </tr>
    <tr>
      <th>2</th>
      <td>EMP0000003</td>
      <td>Alyssa Martinez</td>
      <td>HR</td>
      <td>HR Manager</td>
      <td>Port Christinaport, Saudi Arabia</td>
      <td>Active</td>
      <td>On-site</td>
    </tr>
    <tr>
      <th>3</th>
      <td>EMP0000004</td>
      <td>Nicholas Valdez</td>
      <td>IT</td>
      <td>Software Engineer</td>
      <td>Port Shelbychester, Antigua and Barbuda</td>
      <td>Active</td>
      <td>On-site</td>
    </tr>
    <tr>
      <th>4</th>
      <td>EMP0000005</td>
      <td>Joel Hendricks</td>
      <td>Operations</td>
      <td>Logistics Coordinator</td>
      <td>Lake Kimberly, Palestinian Territory</td>
      <td>Active</td>
      <td>On-site</td>
    </tr>
    <tr>
      <th>...</th>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
    </tr>
    <tr>
      <th>1999995</th>
      <td>EMP1999996</td>
      <td>Cody Russell</td>
      <td>Operations</td>
      <td>Logistics Coordinator</td>
      <td>Casefurt, Serbia</td>
      <td>Active</td>
      <td>Remote</td>
    </tr>
    <tr>
      <th>1999996</th>
      <td>EMP1999997</td>
      <td>Tracey Smith</td>
      <td>IT</td>
      <td>Software Engineer</td>
      <td>Dannyport, Kuwait</td>
      <td>Active</td>
      <td>On-site</td>
    </tr>
    <tr>
      <th>1999997</th>
      <td>EMP1999998</td>
      <td>Tracy Lee</td>
      <td>Sales</td>
      <td>Business Development Manager</td>
      <td>Craighaven, Nigeria</td>
      <td>Active</td>
      <td>Remote</td>
    </tr>
    <tr>
      <th>1999998</th>
      <td>EMP1999999</td>
      <td>Michael Roberson</td>
      <td>IT</td>
      <td>Software Engineer</td>
      <td>Jonathanmouth, Djibouti</td>
      <td>Retired</td>
      <td>On-site</td>
    </tr>
    <tr>
      <th>1999999</th>
      <td>EMP2000000</td>
      <td>Angela Lambert</td>
      <td>HR</td>
      <td>Talent Acquisition Specialist</td>
      <td>Morganchester, Canada</td>
      <td>Active</td>
      <td>Remote</td>
    </tr>
  </tbody>
</table>
<p>2000000 rows × 7 columns</p>
</div>




```python
#Consider the columns having data_type 'Number' only
df.select_dtypes(include = 'number')
```




<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>Performance_Rating</th>
      <th>Experience_Years</th>
      <th>Salary_INR</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>5</td>
      <td>14</td>
      <td>1585363</td>
    </tr>
    <tr>
      <th>1</th>
      <td>2</td>
      <td>7</td>
      <td>847686</td>
    </tr>
    <tr>
      <th>2</th>
      <td>1</td>
      <td>2</td>
      <td>1430084</td>
    </tr>
    <tr>
      <th>3</th>
      <td>1</td>
      <td>1</td>
      <td>990689</td>
    </tr>
    <tr>
      <th>4</th>
      <td>5</td>
      <td>0</td>
      <td>535082</td>
    </tr>
    <tr>
      <th>...</th>
      <td>...</td>
      <td>...</td>
      <td>...</td>
    </tr>
    <tr>
      <th>1999995</th>
      <td>3</td>
      <td>14</td>
      <td>657648</td>
    </tr>
    <tr>
      <th>1999996</th>
      <td>3</td>
      <td>4</td>
      <td>1030109</td>
    </tr>
    <tr>
      <th>1999997</th>
      <td>5</td>
      <td>1</td>
      <td>1313085</td>
    </tr>
    <tr>
      <th>1999998</th>
      <td>4</td>
      <td>2</td>
      <td>1479727</td>
    </tr>
    <tr>
      <th>1999999</th>
      <td>1</td>
      <td>4</td>
      <td>993718</td>
    </tr>
  </tbody>
</table>
<p>2000000 rows × 3 columns</p>
</div>



### **1. What is the distribution of employee_status (active, resigned, retired, terminated)?**



```python
status = df['Status'].value_counts()
status
```




    Status
    Active        1401558
    Resigned       398660
    Retired         99912
    Terminated      99870
    Name: count, dtype: int64




```python
type(status)
```




    pandas.core.series.Series




```python
status.plot(kind = 'pie',ylabel='status', colors = 'mygr', autopct= '%1.1f%%', explode = (0.03,0.03,0.03,0.3))
plt.show()
```


    
![png](output_26_0.png)
    


### **2. What is the distribution of work modes (on-site, remote)?**


```python
work_mode = df['Work_Mode'].value_counts()
work_mode
```




    Work_Mode
    On-site    1199109
    Remote      800891
    Name: count, dtype: int64




```python
work_mode.plot(kind = 'pie',ylabel='work mode', colors = 'cr', autopct= '%1.1f%%', shadow = True)
plt.show()
```


    
![png](output_29_0.png)
    


### **3. How many employees are there in each department?**


```python
dtype_dept = df['Department'].value_counts()
dtype_dept
```




    Department
    IT            601042
    Sales         400031
    Operations    300095
    Marketing     240081
    Finance       199873
    HR            159119
    R&D            99759
    Name: count, dtype: int64




```python
df['Job_Title'].value_counts()

```




    Job_Title
    Software Engineer                300358
    Sales Executive                  199982
    Operations Executive             150058
    Data Analyst                     120375
    Marketing Executive              120154
    Account Manager                  119929
    Accountant                       100307
    DevOps Engineer                   90197
    Logistics Coordinator             90188
    HR Executive                      79348
    SEO Specialist                    71692
    Business Development Manager      60233
    IT Manager                        60224
    Financial Analyst                 59815
    Research Scientist                50017
    Talent Acquisition Specialist     47994
    Supply Chain Manager              44935
    Content Strategist                36154
    CTO                               29888
    Product Developer                 29872
    Finance Manager                   29799
    HR Manager                        23841
    Sales Director                    19887
    Operations Director               14914
    Lab Technician                    14829
    Brand Manager                     12081
    CFO                                9952
    HR Director                        7936
    Innovation Manager                 5041
    Name: count, dtype: int64




```python
plt.figure(figsize=(10,6))
sns.countplot(x = 'Job_Title', data = df)
plt.xticks(rotation = 'vertical')

plt.show()
```


    
![png](output_33_0.png)
    


### **4. What is the average salary by department?**


```python
dept = df.groupby('Department')['Salary_INR'].mean()/1000
dept
```




    Department
    Finance        940.411743
    HR             743.853561
    IT            1129.858151
    Marketing      769.936152
    Operations     754.626253
    R&D            800.377157
    Sales          792.957860
    Name: Salary_INR, dtype: float64




```python
type(dept)
```




    pandas.core.series.Series




```python
dept.plot(x = dept.index, y=dept.values, kind = 'bar', color = 'c', legend = True, width = 0.3)
plt.grid()
plt.title("Average Salary in Departments")
plt.ylabel("Salary")

plt.show()
```


    
![png](output_37_0.png)
    


### **5. Which job title has the highest average salary?**


```python
salary = (df.groupby('Job_Title')['Salary_INR'].mean()/1000).sort_values(ascending=True)
salary.head(10)
```




    Job_Title
    HR Executive             550.548859
    Logistics Coordinator    649.631726
    Accountant               650.076482
    Sales Executive          650.237755
    SEO Specialist           700.456337
    CFO                      795.015873
    Supply Chain Manager     798.168555
    Operations Director      798.298093
    Product Developer        798.652261
    Marketing Executive      798.780404
    Name: Salary_INR, dtype: float64




```python
plt.figure(figsize=(10,6))
salary.plot(x=salary.index, y=salary.values, kind='bar', color='g' )
plt.grid()
plt.title("Average Salary with Job Title")
plt.show()
```


    
![png](output_40_0.png)
    


### **6. What is the average salary in different departments based on the job titles?**


```python
dept_job = (df.groupby(['Department', 'Job_Title'])['Salary_INR'].mean()/1000).sort_values(ascending=True)
dept_job
```




    Department  Job_Title                    
    HR          HR Executive                      550.548859
    Operations  Logistics Coordinator             649.631726
    Finance     Accountant                        650.076482
    Sales       Sales Executive                   650.237755
    Marketing   SEO Specialist                    700.456337
    Finance     CFO                               795.015873
    Operations  Supply Chain Manager              798.168555
                Operations Director               798.298093
    R&D         Product Developer                 798.652261
    Marketing   Marketing Executive               798.780404
    Sales       Sales Director                    799.069374
                Account Manager                   799.373734
    IT          DevOps Engineer                   799.949184
    R&D         Lab Technician                    800.181468
    Operations  Operations Executive              800.350915
    HR          HR Director                       800.694437
    Marketing   Content Strategist                800.760030
    IT          Data Analyst                      800.996380
    R&D         Research Scientist                801.314879
    IT          CTO                               801.402754
    HR          Talent Acquisition Specialist     801.422237
    R&D         Innovation Manager                801.870103
    Marketing   Brand Manager                     803.127787
    Finance     Financial Analyst                1051.522903
    IT          Software Engineer                1199.260843
    Sales       Business Development Manager     1252.016231
    HR          HR Manager                       1252.401915
    Finance     Finance Manager                  1743.241525
    IT          IT Manager                       2098.155777
    Name: Salary_INR, dtype: float64




```python
import random

num_bars = len(dept_job)
random_colors = [f'#{random.randint(0, 0xFFFFFF):06x}' for _ in range(num_bars)]

dept_job.plot(kind='barh', figsize=(10,5), color=random_colors)
plt.title('Average Salary in different Departments')
plt.xlabel('Salary')

plt.savefig('new_chart.png', bbox_inches='tight')
plt.show()
```


    
![png](output_43_0.png)
    


### **7. How many employees Resigned & Terminated in each department?**


```python
df.Status.unique()
```




    array(['Resigned', 'Active', 'Terminated', 'Retired'], dtype=object)




```python
df_Resigned = df[df['Status'] == 'Resigned']
df_Resigned.head()
```




<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>Employee_ID</th>
      <th>Full_Name</th>
      <th>Department</th>
      <th>Job_Title</th>
      <th>Hire_Date</th>
      <th>Location</th>
      <th>Performance_Rating</th>
      <th>Experience_Years</th>
      <th>Status</th>
      <th>Work_Mode</th>
      <th>Salary_INR</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>EMP0000001</td>
      <td>Joshua Nguyen</td>
      <td>IT</td>
      <td>Software Engineer</td>
      <td>2011-08-10</td>
      <td>Isaacland, Denmark</td>
      <td>5</td>
      <td>14</td>
      <td>Resigned</td>
      <td>On-site</td>
      <td>1585363</td>
    </tr>
    <tr>
      <th>8</th>
      <td>EMP0000009</td>
      <td>Cathy Thompson</td>
      <td>Finance</td>
      <td>Financial Analyst</td>
      <td>2018-05-29</td>
      <td>South Catherine, Belize</td>
      <td>4</td>
      <td>7</td>
      <td>Resigned</td>
      <td>Remote</td>
      <td>1138452</td>
    </tr>
    <tr>
      <th>11</th>
      <td>EMP0000012</td>
      <td>Kevin Lowe</td>
      <td>Sales</td>
      <td>Account Manager</td>
      <td>2024-07-02</td>
      <td>East Kent, Qatar</td>
      <td>3</td>
      <td>1</td>
      <td>Resigned</td>
      <td>On-site</td>
      <td>1111759</td>
    </tr>
    <tr>
      <th>16</th>
      <td>EMP0000017</td>
      <td>Robert Martin</td>
      <td>Operations</td>
      <td>Logistics Coordinator</td>
      <td>2025-05-13</td>
      <td>Laurahaven, Afghanistan</td>
      <td>3</td>
      <td>0</td>
      <td>Resigned</td>
      <td>On-site</td>
      <td>859025</td>
    </tr>
    <tr>
      <th>19</th>
      <td>EMP0000020</td>
      <td>Donald Hoffman</td>
      <td>Marketing</td>
      <td>Content Strategist</td>
      <td>2022-04-01</td>
      <td>South James, New Zealand</td>
      <td>3</td>
      <td>3</td>
      <td>Resigned</td>
      <td>On-site</td>
      <td>965154</td>
    </tr>
  </tbody>
</table>
</div>




```python
R_emp = df_Resigned.groupby('Department')['Status'].count()
R_emp
```




    Department
    Finance        40238
    HR             31736
    IT            119852
    Marketing      47793
    Operations     59397
    R&D            19919
    Sales          79725
    Name: Status, dtype: int64




```python
R_emp.plot(x=R_emp.index, y=R_emp.values, kind='bar', color='black', legend = True, label='Resigned')

plt.title("Number of Resigned Employee")
plt.grid()
plt.ylabel('Count')
plt.show()
```


    
![png](output_48_0.png)
    



```python
df_Terminated = df[df['Status'] == 'Terminated']
df_Terminated.head()
```




<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>Employee_ID</th>
      <th>Full_Name</th>
      <th>Department</th>
      <th>Job_Title</th>
      <th>Hire_Date</th>
      <th>Location</th>
      <th>Performance_Rating</th>
      <th>Experience_Years</th>
      <th>Status</th>
      <th>Work_Mode</th>
      <th>Salary_INR</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>20</th>
      <td>EMP0000021</td>
      <td>Mr. Billy Rodgers DDS</td>
      <td>Marketing</td>
      <td>Marketing Executive</td>
      <td>2017-10-12</td>
      <td>West Bryanton, Saint Martin</td>
      <td>3</td>
      <td>7</td>
      <td>Terminated</td>
      <td>On-site</td>
      <td>796532</td>
    </tr>
    <tr>
      <th>33</th>
      <td>EMP0000034</td>
      <td>Steve Carlson</td>
      <td>IT</td>
      <td>Software Engineer</td>
      <td>2020-04-25</td>
      <td>Grahamfurt, Jamaica</td>
      <td>5</td>
      <td>5</td>
      <td>Terminated</td>
      <td>On-site</td>
      <td>1039192</td>
    </tr>
    <tr>
      <th>56</th>
      <td>EMP0000057</td>
      <td>Claire Martinez</td>
      <td>IT</td>
      <td>DevOps Engineer</td>
      <td>2020-01-17</td>
      <td>Garciaton, Libyan Arab Jamahiriya</td>
      <td>5</td>
      <td>5</td>
      <td>Terminated</td>
      <td>Remote</td>
      <td>838341</td>
    </tr>
    <tr>
      <th>100</th>
      <td>EMP0000101</td>
      <td>Johnny Shepard</td>
      <td>Finance</td>
      <td>Accountant</td>
      <td>2023-02-02</td>
      <td>North Briannatown, Cuba</td>
      <td>4</td>
      <td>2</td>
      <td>Terminated</td>
      <td>On-site</td>
      <td>892140</td>
    </tr>
    <tr>
      <th>121</th>
      <td>EMP0000122</td>
      <td>Vanessa Brown</td>
      <td>IT</td>
      <td>Data Analyst</td>
      <td>2017-08-14</td>
      <td>South Teresa, Liechtenstein</td>
      <td>3</td>
      <td>8</td>
      <td>Terminated</td>
      <td>On-site</td>
      <td>495474</td>
    </tr>
  </tbody>
</table>
</div>




```python
T_emp = df_Terminated.groupby('Department')['Status'].count()
T_emp
```




    Department
    Finance        9988
    HR             7861
    IT            29881
    Marketing     12044
    Operations    14884
    R&D            4998
    Sales         20214
    Name: Status, dtype: int64




```python
T_emp.plot(x=T_emp.index, y=T_emp.values, kind='bar', color='orange', legend = True, label='Terminated')

plt.title("Number of Terminated Employee")
plt.grid()
plt.ylabel('Count')
plt.show()
```


    
![png](output_51_0.png)
    



```python
plt.figure(figsize=(8,4))
R_emp.plot(x=R_emp.index, y=R_emp.values, kind='bar', color='black', legend = True, label='Resigned')
T_emp.plot(x=T_emp.index, y=T_emp.values, kind='bar', color='orange', legend = True, label='Terminated')
plt.grid()
plt.legend(title = 'Employee Status')
plt.ylabel("Count of Employee")

plt.show()
```


    
![png](output_52_0.png)
    


### **8. How does salary vary with years of experience?**


```python
df['Experience_Years'].value_counts()
```




    Experience_Years
    3     200522
    2     199924
    4     199866
    1     199162
    0     198775
    6     160410
    9     160223
    8     160212
    5     160112
    7     159005
    10     41209
    13     40149
    11     40146
    14     40005
    12     39709
    15       571
    Name: count, dtype: int64




```python
df.groupby('Experience_Years')['Salary_INR'].mean()
```




    Experience_Years
    0     896737.454775
    1     895903.759824
    2     896755.652313
    3     896861.245240
    4     897944.573965
    5     896484.084828
    6     896012.632467
    7     895722.673960
    8     897148.361090
    9     898482.940577
    10    895662.027882
    11    901452.750112
    12    896432.933416
    13    898790.197041
    14    895610.790251
    15    895647.401051
    Name: Salary_INR, dtype: float64



### **9. What is the average performance rating by department?**


```python
PR = df.groupby('Department')['Performance_Rating'].mean()
PR
```




    Department
    Finance       2.996818
    HR            2.995670
    IT            2.998216
    Marketing     3.004736
    Operations    2.996081
    R&D           3.001885
    Sales         3.006362
    Name: Performance_Rating, dtype: float64




```python
plt.figure(figsize=(10,4))
PR.plot(x=PR.index, y=PR.values, kind='bar', color='lightgreen')
plt.title("Average Performance Rating by Department")
plt.ylabel("Rating")

plt.show()
```


    
![png](output_58_0.png)
    


### **10. Which country have the highest concentration of employees?**


```python
df['Country'] = df['Location'].apply(lambda x: x.split(',')[1].strip())
```


```python
df.head()
```




<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>Employee_ID</th>
      <th>Full_Name</th>
      <th>Department</th>
      <th>Job_Title</th>
      <th>Hire_Date</th>
      <th>Location</th>
      <th>Performance_Rating</th>
      <th>Experience_Years</th>
      <th>Status</th>
      <th>Work_Mode</th>
      <th>Salary_INR</th>
      <th>Country</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>EMP0000001</td>
      <td>Joshua Nguyen</td>
      <td>IT</td>
      <td>Software Engineer</td>
      <td>2011-08-10</td>
      <td>Isaacland, Denmark</td>
      <td>5</td>
      <td>14</td>
      <td>Resigned</td>
      <td>On-site</td>
      <td>1585363</td>
      <td>Denmark</td>
    </tr>
    <tr>
      <th>1</th>
      <td>EMP0000002</td>
      <td>Julie Williams</td>
      <td>Marketing</td>
      <td>SEO Specialist</td>
      <td>2018-03-02</td>
      <td>Anthonyside, Costa Rica</td>
      <td>2</td>
      <td>7</td>
      <td>Active</td>
      <td>On-site</td>
      <td>847686</td>
      <td>Costa Rica</td>
    </tr>
    <tr>
      <th>2</th>
      <td>EMP0000003</td>
      <td>Alyssa Martinez</td>
      <td>HR</td>
      <td>HR Manager</td>
      <td>2023-03-20</td>
      <td>Port Christinaport, Saudi Arabia</td>
      <td>1</td>
      <td>2</td>
      <td>Active</td>
      <td>On-site</td>
      <td>1430084</td>
      <td>Saudi Arabia</td>
    </tr>
    <tr>
      <th>3</th>
      <td>EMP0000004</td>
      <td>Nicholas Valdez</td>
      <td>IT</td>
      <td>Software Engineer</td>
      <td>2023-10-12</td>
      <td>Port Shelbychester, Antigua and Barbuda</td>
      <td>1</td>
      <td>1</td>
      <td>Active</td>
      <td>On-site</td>
      <td>990689</td>
      <td>Antigua and Barbuda</td>
    </tr>
    <tr>
      <th>4</th>
      <td>EMP0000005</td>
      <td>Joel Hendricks</td>
      <td>Operations</td>
      <td>Logistics Coordinator</td>
      <td>2024-12-09</td>
      <td>Lake Kimberly, Palestinian Territory</td>
      <td>5</td>
      <td>0</td>
      <td>Active</td>
      <td>On-site</td>
      <td>535082</td>
      <td>Palestinian Territory</td>
    </tr>
  </tbody>
</table>
</div>




```python
df['Country'].nunique()
```




    243




```python
df['Country'].value_counts()
```




    Country
    Congo                     16286
    Korea                     16285
    Sri Lanka                  8409
    Switzerland                8391
    British Virgin Islands     8373
                              ...  
    Indonesia                  7983
    Kazakhstan                 7973
    Montenegro                 7972
    Bhutan                     7971
    Palestinian Territory      7895
    Name: count, Length: 243, dtype: int64



### **11. Is there a correlation between performance rating and salary?**


```python
#get the correlation using corr()
df['Performance_Rating'].corr(df['Salary_INR'])
```




    np.float64(-0.00020919799940916325)




```python
#alternate command for correlation

df[['Performance_Rating', 'Salary_INR']].corr()
```




<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>Performance_Rating</th>
      <th>Salary_INR</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>Performance_Rating</th>
      <td>1.000000</td>
      <td>-0.000209</td>
    </tr>
    <tr>
      <th>Salary_INR</th>
      <td>-0.000209</td>
      <td>1.000000</td>
    </tr>
  </tbody>
</table>
</div>




```python
#Showing correlation with Heatmap

sns.heatmap(df.corr(numeric_only=True));

plt.show()
```


    
![png](output_67_0.png)
    


### **12. How has the number of hires changed over time (per year)?**


```python
df.Hire_Date.dtype
```




    dtype('<M8[ns]')




```python
#Insert a column 'Year'
df.insert(5, 'Year', df['Hire_Date'].dt.year)
```


```python
df.head()
```




<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>Employee_ID</th>
      <th>Full_Name</th>
      <th>Department</th>
      <th>Job_Title</th>
      <th>Hire_Date</th>
      <th>Year</th>
      <th>Location</th>
      <th>Performance_Rating</th>
      <th>Experience_Years</th>
      <th>Status</th>
      <th>Work_Mode</th>
      <th>Salary_INR</th>
      <th>Country</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>EMP0000001</td>
      <td>Joshua Nguyen</td>
      <td>IT</td>
      <td>Software Engineer</td>
      <td>2011-08-10</td>
      <td>2011</td>
      <td>Isaacland, Denmark</td>
      <td>5</td>
      <td>14</td>
      <td>Resigned</td>
      <td>On-site</td>
      <td>1585363</td>
      <td>Denmark</td>
    </tr>
    <tr>
      <th>1</th>
      <td>EMP0000002</td>
      <td>Julie Williams</td>
      <td>Marketing</td>
      <td>SEO Specialist</td>
      <td>2018-03-02</td>
      <td>2018</td>
      <td>Anthonyside, Costa Rica</td>
      <td>2</td>
      <td>7</td>
      <td>Active</td>
      <td>On-site</td>
      <td>847686</td>
      <td>Costa Rica</td>
    </tr>
    <tr>
      <th>2</th>
      <td>EMP0000003</td>
      <td>Alyssa Martinez</td>
      <td>HR</td>
      <td>HR Manager</td>
      <td>2023-03-20</td>
      <td>2023</td>
      <td>Port Christinaport, Saudi Arabia</td>
      <td>1</td>
      <td>2</td>
      <td>Active</td>
      <td>On-site</td>
      <td>1430084</td>
      <td>Saudi Arabia</td>
    </tr>
    <tr>
      <th>3</th>
      <td>EMP0000004</td>
      <td>Nicholas Valdez</td>
      <td>IT</td>
      <td>Software Engineer</td>
      <td>2023-10-12</td>
      <td>2023</td>
      <td>Port Shelbychester, Antigua and Barbuda</td>
      <td>1</td>
      <td>1</td>
      <td>Active</td>
      <td>On-site</td>
      <td>990689</td>
      <td>Antigua and Barbuda</td>
    </tr>
    <tr>
      <th>4</th>
      <td>EMP0000005</td>
      <td>Joel Hendricks</td>
      <td>Operations</td>
      <td>Logistics Coordinator</td>
      <td>2024-12-09</td>
      <td>2024</td>
      <td>Lake Kimberly, Palestinian Territory</td>
      <td>5</td>
      <td>0</td>
      <td>Active</td>
      <td>On-site</td>
      <td>535082</td>
      <td>Palestinian Territory</td>
    </tr>
  </tbody>
</table>
</div>




```python
df.Year.nunique()
```




    16




```python
df.Year.unique()
```




    array([2011, 2018, 2023, 2024, 2021, 2016, 2020, 2015, 2025, 2022, 2017,
           2019, 2014, 2013, 2012, 2010], dtype=int32)




```python
hire = df.groupby('Year')['Employee_ID'].count()
hire
```




    Year
    2010     15520
    2011     40089
    2012     39765
    2013     39988
    2014     40202
    2015     85984
    2016    160249
    2017    160363
    2018    159658
    2019    160202
    2020    175460
    2021    199366
    2022    201373
    2023    198982
    2024    200001
    2025    122798
    Name: Employee_ID, dtype: int64




```python
plt.figure(figsize=(10,4))
hire.plot(x=hire.index, y=hire.values, kind='bar', color='violet')

plt.title("No. opf Employees Hired in any Year")
plt.ylabel('Count')
plt.grid(True, color='w')

plt.show()
```


    
![png](output_75_0.png)
    


### **13. Compare salaries of Remote Vs. On-Site employees -- Is there significant difference?**


```python
df.groupby('Work_Mode')['Salary_INR'].mean()
```




    Work_Mode
    On-site    896835.945792
    Remote     896965.326373
    Name: Salary_INR, dtype: float64



### **14. Find the top 10 employees with the highest salary in each department.**


```python
top_10 = df.groupby('Department').apply(lambda x: x.nlargest(10, 'Salary_INR'), include_groups=False)
```


```python
top_10.head(40)
```




<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th></th>
      <th>Employee_ID</th>
      <th>Full_Name</th>
      <th>Job_Title</th>
      <th>Hire_Date</th>
      <th>Year</th>
      <th>Location</th>
      <th>Performance_Rating</th>
      <th>Experience_Years</th>
      <th>Status</th>
      <th>Work_Mode</th>
      <th>Salary_INR</th>
      <th>Country</th>
    </tr>
    <tr>
      <th>Department</th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th rowspan="10" valign="top">Finance</th>
      <th>888712</th>
      <td>EMP0888713</td>
      <td>Christopher Sloan</td>
      <td>Finance Manager</td>
      <td>2011-07-19</td>
      <td>2011</td>
      <td>East Ashley, Portugal</td>
      <td>1</td>
      <td>14</td>
      <td>Active</td>
      <td>On-site</td>
      <td>2499958</td>
      <td>Portugal</td>
    </tr>
    <tr>
      <th>695808</th>
      <td>EMP0695809</td>
      <td>Todd Rodgers</td>
      <td>Finance Manager</td>
      <td>2019-12-27</td>
      <td>2019</td>
      <td>North Taylor, Ghana</td>
      <td>1</td>
      <td>5</td>
      <td>Active</td>
      <td>On-site</td>
      <td>2499929</td>
      <td>Ghana</td>
    </tr>
    <tr>
      <th>459273</th>
      <td>EMP0459274</td>
      <td>Angela Payne</td>
      <td>Finance Manager</td>
      <td>2021-08-12</td>
      <td>2021</td>
      <td>South Ravenport, Isle of Man</td>
      <td>5</td>
      <td>4</td>
      <td>Active</td>
      <td>Remote</td>
      <td>2499925</td>
      <td>Isle of Man</td>
    </tr>
    <tr>
      <th>750893</th>
      <td>EMP0750894</td>
      <td>Nina Lara</td>
      <td>Finance Manager</td>
      <td>2021-10-19</td>
      <td>2021</td>
      <td>North Christopher, American Samoa</td>
      <td>4</td>
      <td>3</td>
      <td>Active</td>
      <td>On-site</td>
      <td>2499813</td>
      <td>American Samoa</td>
    </tr>
    <tr>
      <th>780290</th>
      <td>EMP0780291</td>
      <td>Brittany Thompson</td>
      <td>Finance Manager</td>
      <td>2021-07-23</td>
      <td>2021</td>
      <td>East Melissaside, Martinique</td>
      <td>1</td>
      <td>4</td>
      <td>Active</td>
      <td>On-site</td>
      <td>2499786</td>
      <td>Martinique</td>
    </tr>
    <tr>
      <th>1316795</th>
      <td>EMP1316796</td>
      <td>Larry Wilson</td>
      <td>Finance Manager</td>
      <td>2015-01-30</td>
      <td>2015</td>
      <td>Lopezmouth, Philippines</td>
      <td>5</td>
      <td>10</td>
      <td>Active</td>
      <td>On-site</td>
      <td>2499751</td>
      <td>Philippines</td>
    </tr>
    <tr>
      <th>737507</th>
      <td>EMP0737508</td>
      <td>Alexis Schroeder</td>
      <td>Finance Manager</td>
      <td>2024-10-28</td>
      <td>2024</td>
      <td>Teresamouth, Cameroon</td>
      <td>4</td>
      <td>0</td>
      <td>Resigned</td>
      <td>Remote</td>
      <td>2499732</td>
      <td>Cameroon</td>
    </tr>
    <tr>
      <th>781352</th>
      <td>EMP0781353</td>
      <td>Sarah Jones</td>
      <td>Finance Manager</td>
      <td>2018-04-02</td>
      <td>2018</td>
      <td>South Jared, Ghana</td>
      <td>5</td>
      <td>7</td>
      <td>Active</td>
      <td>Remote</td>
      <td>2499674</td>
      <td>Ghana</td>
    </tr>
    <tr>
      <th>803785</th>
      <td>EMP0803786</td>
      <td>Jose Anderson</td>
      <td>Finance Manager</td>
      <td>2020-11-17</td>
      <td>2020</td>
      <td>Bryantown, Russian Federation</td>
      <td>4</td>
      <td>4</td>
      <td>Active</td>
      <td>On-site</td>
      <td>2499629</td>
      <td>Russian Federation</td>
    </tr>
    <tr>
      <th>905337</th>
      <td>EMP0905338</td>
      <td>Jennifer Dominguez</td>
      <td>Finance Manager</td>
      <td>2018-03-22</td>
      <td>2018</td>
      <td>Port Jerryfort, Japan</td>
      <td>2</td>
      <td>7</td>
      <td>Active</td>
      <td>Remote</td>
      <td>2499601</td>
      <td>Japan</td>
    </tr>
    <tr>
      <th rowspan="10" valign="top">HR</th>
      <th>223845</th>
      <td>EMP0223846</td>
      <td>Ethan Jones</td>
      <td>HR Manager</td>
      <td>2021-03-09</td>
      <td>2021</td>
      <td>Port Ashley, Bouvet Island (Bouvetoya)</td>
      <td>2</td>
      <td>4</td>
      <td>Active</td>
      <td>Remote</td>
      <td>1799839</td>
      <td>Bouvet Island (Bouvetoya)</td>
    </tr>
    <tr>
      <th>1068270</th>
      <td>EMP1068271</td>
      <td>Austin Hall</td>
      <td>HR Manager</td>
      <td>2017-10-04</td>
      <td>2017</td>
      <td>Jenniferhaven, Czech Republic</td>
      <td>2</td>
      <td>7</td>
      <td>Active</td>
      <td>Remote</td>
      <td>1799791</td>
      <td>Czech Republic</td>
    </tr>
    <tr>
      <th>1541972</th>
      <td>EMP1541973</td>
      <td>Daniel Wilson</td>
      <td>HR Manager</td>
      <td>2025-04-18</td>
      <td>2025</td>
      <td>East Nicholas, El Salvador</td>
      <td>5</td>
      <td>0</td>
      <td>Active</td>
      <td>Remote</td>
      <td>1799769</td>
      <td>El Salvador</td>
    </tr>
    <tr>
      <th>1861401</th>
      <td>EMP1861402</td>
      <td>Amanda Everett</td>
      <td>HR Manager</td>
      <td>2010-09-29</td>
      <td>2010</td>
      <td>East Kayla, Brazil</td>
      <td>2</td>
      <td>14</td>
      <td>Active</td>
      <td>Remote</td>
      <td>1799759</td>
      <td>Brazil</td>
    </tr>
    <tr>
      <th>553718</th>
      <td>EMP0553719</td>
      <td>Michelle Snyder</td>
      <td>HR Manager</td>
      <td>2018-04-06</td>
      <td>2018</td>
      <td>Patrickberg, Syrian Arab Republic</td>
      <td>2</td>
      <td>7</td>
      <td>Active</td>
      <td>On-site</td>
      <td>1799728</td>
      <td>Syrian Arab Republic</td>
    </tr>
    <tr>
      <th>674999</th>
      <td>EMP0675000</td>
      <td>Andre Velasquez</td>
      <td>HR Manager</td>
      <td>2021-08-03</td>
      <td>2021</td>
      <td>North Louisstad, Cyprus</td>
      <td>1</td>
      <td>4</td>
      <td>Active</td>
      <td>Remote</td>
      <td>1799705</td>
      <td>Cyprus</td>
    </tr>
    <tr>
      <th>230232</th>
      <td>EMP0230233</td>
      <td>Carrie Davis</td>
      <td>HR Manager</td>
      <td>2025-05-30</td>
      <td>2025</td>
      <td>Mauricestad, North Macedonia</td>
      <td>5</td>
      <td>0</td>
      <td>Terminated</td>
      <td>On-site</td>
      <td>1799625</td>
      <td>North Macedonia</td>
    </tr>
    <tr>
      <th>1489953</th>
      <td>EMP1489954</td>
      <td>Gregory Pearson</td>
      <td>HR Manager</td>
      <td>2022-03-06</td>
      <td>2022</td>
      <td>New Amystad, Croatia</td>
      <td>2</td>
      <td>3</td>
      <td>Active</td>
      <td>On-site</td>
      <td>1799598</td>
      <td>Croatia</td>
    </tr>
    <tr>
      <th>1863268</th>
      <td>EMP1863269</td>
      <td>Dr. Shawn Gibson</td>
      <td>HR Manager</td>
      <td>2022-05-13</td>
      <td>2022</td>
      <td>Port Ashleyside, British Virgin Islands</td>
      <td>5</td>
      <td>3</td>
      <td>Active</td>
      <td>On-site</td>
      <td>1799559</td>
      <td>British Virgin Islands</td>
    </tr>
    <tr>
      <th>1708267</th>
      <td>EMP1708268</td>
      <td>Anna Munoz</td>
      <td>HR Manager</td>
      <td>2019-08-06</td>
      <td>2019</td>
      <td>Lake Ericaville, Cook Islands</td>
      <td>4</td>
      <td>6</td>
      <td>Active</td>
      <td>Remote</td>
      <td>1799535</td>
      <td>Cook Islands</td>
    </tr>
    <tr>
      <th rowspan="10" valign="top">IT</th>
      <th>1697605</th>
      <td>EMP1697606</td>
      <td>Kathryn Owens</td>
      <td>IT Manager</td>
      <td>2018-02-22</td>
      <td>2018</td>
      <td>Adamsborough, Greenland</td>
      <td>5</td>
      <td>7</td>
      <td>Active</td>
      <td>Remote</td>
      <td>2999976</td>
      <td>Greenland</td>
    </tr>
    <tr>
      <th>1284141</th>
      <td>EMP1284142</td>
      <td>Robert Bowman</td>
      <td>IT Manager</td>
      <td>2010-10-14</td>
      <td>2010</td>
      <td>Lake Brianna, Greece</td>
      <td>2</td>
      <td>14</td>
      <td>Terminated</td>
      <td>Remote</td>
      <td>2999973</td>
      <td>Greece</td>
    </tr>
    <tr>
      <th>1912378</th>
      <td>EMP1912379</td>
      <td>Christina Delgado</td>
      <td>IT Manager</td>
      <td>2018-06-24</td>
      <td>2018</td>
      <td>Lake Jesusview, Chile</td>
      <td>5</td>
      <td>7</td>
      <td>Retired</td>
      <td>On-site</td>
      <td>2999944</td>
      <td>Chile</td>
    </tr>
    <tr>
      <th>1904593</th>
      <td>EMP1904594</td>
      <td>Donald Cohen</td>
      <td>IT Manager</td>
      <td>2017-11-21</td>
      <td>2017</td>
      <td>North Michaelchester, Latvia</td>
      <td>4</td>
      <td>7</td>
      <td>Active</td>
      <td>Remote</td>
      <td>2999906</td>
      <td>Latvia</td>
    </tr>
    <tr>
      <th>645146</th>
      <td>EMP0645147</td>
      <td>Brandon Rodriguez</td>
      <td>IT Manager</td>
      <td>2016-09-11</td>
      <td>2016</td>
      <td>Greenfort, Liechtenstein</td>
      <td>2</td>
      <td>8</td>
      <td>Retired</td>
      <td>Remote</td>
      <td>2999889</td>
      <td>Liechtenstein</td>
    </tr>
    <tr>
      <th>766571</th>
      <td>EMP0766572</td>
      <td>Dr. David Mitchell</td>
      <td>IT Manager</td>
      <td>2019-10-07</td>
      <td>2019</td>
      <td>Lynnport, Mayotte</td>
      <td>2</td>
      <td>5</td>
      <td>Active</td>
      <td>On-site</td>
      <td>2999881</td>
      <td>Mayotte</td>
    </tr>
    <tr>
      <th>1257897</th>
      <td>EMP1257898</td>
      <td>Cassandra Morales</td>
      <td>IT Manager</td>
      <td>2023-08-09</td>
      <td>2023</td>
      <td>Port Catherinehaven, Slovenia</td>
      <td>4</td>
      <td>2</td>
      <td>Active</td>
      <td>On-site</td>
      <td>2999831</td>
      <td>Slovenia</td>
    </tr>
    <tr>
      <th>1734354</th>
      <td>EMP1734355</td>
      <td>Debra Rivera</td>
      <td>IT Manager</td>
      <td>2022-06-13</td>
      <td>2022</td>
      <td>Reidfort, North Macedonia</td>
      <td>2</td>
      <td>3</td>
      <td>Active</td>
      <td>On-site</td>
      <td>2999811</td>
      <td>North Macedonia</td>
    </tr>
    <tr>
      <th>369339</th>
      <td>EMP0369340</td>
      <td>Douglas Mann</td>
      <td>IT Manager</td>
      <td>2021-12-22</td>
      <td>2021</td>
      <td>New Jodichester, Korea</td>
      <td>1</td>
      <td>3</td>
      <td>Active</td>
      <td>On-site</td>
      <td>2999797</td>
      <td>Korea</td>
    </tr>
    <tr>
      <th>1645827</th>
      <td>EMP1645828</td>
      <td>Jennifer Reynolds</td>
      <td>IT Manager</td>
      <td>2021-02-05</td>
      <td>2021</td>
      <td>New Lorimouth, Sri Lanka</td>
      <td>2</td>
      <td>4</td>
      <td>Active</td>
      <td>Remote</td>
      <td>2999751</td>
      <td>Sri Lanka</td>
    </tr>
    <tr>
      <th rowspan="10" valign="top">Marketing</th>
      <th>1268998</th>
      <td>EMP1268999</td>
      <td>Shannon Fox</td>
      <td>Marketing Executive</td>
      <td>2017-10-30</td>
      <td>2017</td>
      <td>Lake Abigailhaven, South Georgia and the South...</td>
      <td>4</td>
      <td>7</td>
      <td>Active</td>
      <td>On-site</td>
      <td>1199997</td>
      <td>South Georgia and the South Sandwich Islands</td>
    </tr>
    <tr>
      <th>1015129</th>
      <td>EMP1015130</td>
      <td>Laura Allen</td>
      <td>Content Strategist</td>
      <td>2024-06-28</td>
      <td>2024</td>
      <td>East Cheryl, Colombia</td>
      <td>5</td>
      <td>1</td>
      <td>Active</td>
      <td>On-site</td>
      <td>1199995</td>
      <td>Colombia</td>
    </tr>
    <tr>
      <th>1214216</th>
      <td>EMP1214217</td>
      <td>Rebecca Davies</td>
      <td>Content Strategist</td>
      <td>2014-10-02</td>
      <td>2014</td>
      <td>Lake Kimberly, Haiti</td>
      <td>4</td>
      <td>10</td>
      <td>Active</td>
      <td>On-site</td>
      <td>1199989</td>
      <td>Haiti</td>
    </tr>
    <tr>
      <th>373011</th>
      <td>EMP0373012</td>
      <td>Dylan Davis</td>
      <td>Marketing Executive</td>
      <td>2025-02-01</td>
      <td>2025</td>
      <td>North Jeremy, Timor-Leste</td>
      <td>4</td>
      <td>0</td>
      <td>Active</td>
      <td>On-site</td>
      <td>1199988</td>
      <td>Timor-Leste</td>
    </tr>
    <tr>
      <th>158254</th>
      <td>EMP0158255</td>
      <td>Jamie Carr</td>
      <td>Marketing Executive</td>
      <td>2012-05-20</td>
      <td>2012</td>
      <td>Lake Jamie, Luxembourg</td>
      <td>3</td>
      <td>13</td>
      <td>Resigned</td>
      <td>On-site</td>
      <td>1199971</td>
      <td>Luxembourg</td>
    </tr>
    <tr>
      <th>1848468</th>
      <td>EMP1848469</td>
      <td>Lisa Warren</td>
      <td>Marketing Executive</td>
      <td>2019-10-29</td>
      <td>2019</td>
      <td>North Kimfurt, Cuba</td>
      <td>3</td>
      <td>5</td>
      <td>Active</td>
      <td>On-site</td>
      <td>1199964</td>
      <td>Cuba</td>
    </tr>
    <tr>
      <th>814806</th>
      <td>EMP0814807</td>
      <td>Daniel Cline</td>
      <td>Marketing Executive</td>
      <td>2021-03-07</td>
      <td>2021</td>
      <td>Terrancetown, Jersey</td>
      <td>4</td>
      <td>4</td>
      <td>Active</td>
      <td>On-site</td>
      <td>1199959</td>
      <td>Jersey</td>
    </tr>
    <tr>
      <th>1117910</th>
      <td>EMP1117911</td>
      <td>Tyler Fritz</td>
      <td>Content Strategist</td>
      <td>2023-11-08</td>
      <td>2023</td>
      <td>Wadeland, Mexico</td>
      <td>5</td>
      <td>1</td>
      <td>Active</td>
      <td>Remote</td>
      <td>1199957</td>
      <td>Mexico</td>
    </tr>
    <tr>
      <th>1062763</th>
      <td>EMP1062764</td>
      <td>John Howard</td>
      <td>Marketing Executive</td>
      <td>2019-05-05</td>
      <td>2019</td>
      <td>Kellieburgh, Bulgaria</td>
      <td>2</td>
      <td>6</td>
      <td>Active</td>
      <td>On-site</td>
      <td>1199955</td>
      <td>Bulgaria</td>
    </tr>
    <tr>
      <th>1468982</th>
      <td>EMP1468983</td>
      <td>Russell Parker</td>
      <td>Marketing Executive</td>
      <td>2014-11-11</td>
      <td>2014</td>
      <td>East Heather, Guyana</td>
      <td>3</td>
      <td>10</td>
      <td>Resigned</td>
      <td>On-site</td>
      <td>1199954</td>
      <td>Guyana</td>
    </tr>
  </tbody>
</table>
</div>




```python
top_10.tail(40)
```




<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th></th>
      <th>Employee_ID</th>
      <th>Full_Name</th>
      <th>Job_Title</th>
      <th>Hire_Date</th>
      <th>Year</th>
      <th>Location</th>
      <th>Performance_Rating</th>
      <th>Experience_Years</th>
      <th>Status</th>
      <th>Work_Mode</th>
      <th>Salary_INR</th>
      <th>Country</th>
    </tr>
    <tr>
      <th>Department</th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th rowspan="10" valign="top">Marketing</th>
      <th>1268998</th>
      <td>EMP1268999</td>
      <td>Shannon Fox</td>
      <td>Marketing Executive</td>
      <td>2017-10-30</td>
      <td>2017</td>
      <td>Lake Abigailhaven, South Georgia and the South...</td>
      <td>4</td>
      <td>7</td>
      <td>Active</td>
      <td>On-site</td>
      <td>1199997</td>
      <td>South Georgia and the South Sandwich Islands</td>
    </tr>
    <tr>
      <th>1015129</th>
      <td>EMP1015130</td>
      <td>Laura Allen</td>
      <td>Content Strategist</td>
      <td>2024-06-28</td>
      <td>2024</td>
      <td>East Cheryl, Colombia</td>
      <td>5</td>
      <td>1</td>
      <td>Active</td>
      <td>On-site</td>
      <td>1199995</td>
      <td>Colombia</td>
    </tr>
    <tr>
      <th>1214216</th>
      <td>EMP1214217</td>
      <td>Rebecca Davies</td>
      <td>Content Strategist</td>
      <td>2014-10-02</td>
      <td>2014</td>
      <td>Lake Kimberly, Haiti</td>
      <td>4</td>
      <td>10</td>
      <td>Active</td>
      <td>On-site</td>
      <td>1199989</td>
      <td>Haiti</td>
    </tr>
    <tr>
      <th>373011</th>
      <td>EMP0373012</td>
      <td>Dylan Davis</td>
      <td>Marketing Executive</td>
      <td>2025-02-01</td>
      <td>2025</td>
      <td>North Jeremy, Timor-Leste</td>
      <td>4</td>
      <td>0</td>
      <td>Active</td>
      <td>On-site</td>
      <td>1199988</td>
      <td>Timor-Leste</td>
    </tr>
    <tr>
      <th>158254</th>
      <td>EMP0158255</td>
      <td>Jamie Carr</td>
      <td>Marketing Executive</td>
      <td>2012-05-20</td>
      <td>2012</td>
      <td>Lake Jamie, Luxembourg</td>
      <td>3</td>
      <td>13</td>
      <td>Resigned</td>
      <td>On-site</td>
      <td>1199971</td>
      <td>Luxembourg</td>
    </tr>
    <tr>
      <th>1848468</th>
      <td>EMP1848469</td>
      <td>Lisa Warren</td>
      <td>Marketing Executive</td>
      <td>2019-10-29</td>
      <td>2019</td>
      <td>North Kimfurt, Cuba</td>
      <td>3</td>
      <td>5</td>
      <td>Active</td>
      <td>On-site</td>
      <td>1199964</td>
      <td>Cuba</td>
    </tr>
    <tr>
      <th>814806</th>
      <td>EMP0814807</td>
      <td>Daniel Cline</td>
      <td>Marketing Executive</td>
      <td>2021-03-07</td>
      <td>2021</td>
      <td>Terrancetown, Jersey</td>
      <td>4</td>
      <td>4</td>
      <td>Active</td>
      <td>On-site</td>
      <td>1199959</td>
      <td>Jersey</td>
    </tr>
    <tr>
      <th>1117910</th>
      <td>EMP1117911</td>
      <td>Tyler Fritz</td>
      <td>Content Strategist</td>
      <td>2023-11-08</td>
      <td>2023</td>
      <td>Wadeland, Mexico</td>
      <td>5</td>
      <td>1</td>
      <td>Active</td>
      <td>Remote</td>
      <td>1199957</td>
      <td>Mexico</td>
    </tr>
    <tr>
      <th>1062763</th>
      <td>EMP1062764</td>
      <td>John Howard</td>
      <td>Marketing Executive</td>
      <td>2019-05-05</td>
      <td>2019</td>
      <td>Kellieburgh, Bulgaria</td>
      <td>2</td>
      <td>6</td>
      <td>Active</td>
      <td>On-site</td>
      <td>1199955</td>
      <td>Bulgaria</td>
    </tr>
    <tr>
      <th>1468982</th>
      <td>EMP1468983</td>
      <td>Russell Parker</td>
      <td>Marketing Executive</td>
      <td>2014-11-11</td>
      <td>2014</td>
      <td>East Heather, Guyana</td>
      <td>3</td>
      <td>10</td>
      <td>Resigned</td>
      <td>On-site</td>
      <td>1199954</td>
      <td>Guyana</td>
    </tr>
    <tr>
      <th rowspan="10" valign="top">Operations</th>
      <th>61771</th>
      <td>EMP0061772</td>
      <td>Rachel Rodriguez</td>
      <td>Operations Executive</td>
      <td>2020-02-26</td>
      <td>2020</td>
      <td>Lake Anthonyborough, American Samoa</td>
      <td>2</td>
      <td>5</td>
      <td>Active</td>
      <td>On-site</td>
      <td>1199991</td>
      <td>American Samoa</td>
    </tr>
    <tr>
      <th>1145588</th>
      <td>EMP1145589</td>
      <td>Daniel Ramirez</td>
      <td>Operations Executive</td>
      <td>2018-03-10</td>
      <td>2018</td>
      <td>East Tonyburgh, Austria</td>
      <td>4</td>
      <td>7</td>
      <td>Resigned</td>
      <td>Remote</td>
      <td>1199985</td>
      <td>Austria</td>
    </tr>
    <tr>
      <th>1219675</th>
      <td>EMP1219676</td>
      <td>Deborah Brown</td>
      <td>Operations Executive</td>
      <td>2017-10-31</td>
      <td>2017</td>
      <td>North Isaiahberg, Kazakhstan</td>
      <td>4</td>
      <td>7</td>
      <td>Active</td>
      <td>On-site</td>
      <td>1199977</td>
      <td>Kazakhstan</td>
    </tr>
    <tr>
      <th>1462996</th>
      <td>EMP1462997</td>
      <td>John Stevens</td>
      <td>Operations Executive</td>
      <td>2022-07-04</td>
      <td>2022</td>
      <td>Victorton, Netherlands</td>
      <td>3</td>
      <td>3</td>
      <td>Active</td>
      <td>Remote</td>
      <td>1199977</td>
      <td>Netherlands</td>
    </tr>
    <tr>
      <th>602560</th>
      <td>EMP0602561</td>
      <td>Cynthia Price</td>
      <td>Supply Chain Manager</td>
      <td>2025-03-21</td>
      <td>2025</td>
      <td>West Briantown, Cuba</td>
      <td>3</td>
      <td>0</td>
      <td>Active</td>
      <td>On-site</td>
      <td>1199973</td>
      <td>Cuba</td>
    </tr>
    <tr>
      <th>578541</th>
      <td>EMP0578542</td>
      <td>Joshua Flores</td>
      <td>Operations Executive</td>
      <td>2018-06-22</td>
      <td>2018</td>
      <td>Hughesmouth, Egypt</td>
      <td>1</td>
      <td>7</td>
      <td>Retired</td>
      <td>On-site</td>
      <td>1199971</td>
      <td>Egypt</td>
    </tr>
    <tr>
      <th>1639976</th>
      <td>EMP1639977</td>
      <td>Stacie Johnson</td>
      <td>Operations Executive</td>
      <td>2016-07-11</td>
      <td>2016</td>
      <td>Samanthachester, Netherlands Antilles</td>
      <td>5</td>
      <td>9</td>
      <td>Active</td>
      <td>On-site</td>
      <td>1199970</td>
      <td>Netherlands Antilles</td>
    </tr>
    <tr>
      <th>1511593</th>
      <td>EMP1511594</td>
      <td>Shannon Lee</td>
      <td>Operations Executive</td>
      <td>2018-04-23</td>
      <td>2018</td>
      <td>Lake Michelleland, Belize</td>
      <td>5</td>
      <td>7</td>
      <td>Active</td>
      <td>On-site</td>
      <td>1199963</td>
      <td>Belize</td>
    </tr>
    <tr>
      <th>1729961</th>
      <td>EMP1729962</td>
      <td>Henry Hernandez</td>
      <td>Operations Executive</td>
      <td>2015-10-16</td>
      <td>2015</td>
      <td>Danieltown, Rwanda</td>
      <td>2</td>
      <td>9</td>
      <td>Active</td>
      <td>On-site</td>
      <td>1199961</td>
      <td>Rwanda</td>
    </tr>
    <tr>
      <th>1178609</th>
      <td>EMP1178610</td>
      <td>Mark Wilson</td>
      <td>Operations Executive</td>
      <td>2020-03-30</td>
      <td>2020</td>
      <td>North Ernestton, Bouvet Island (Bouvetoya)</td>
      <td>1</td>
      <td>5</td>
      <td>Active</td>
      <td>Remote</td>
      <td>1199956</td>
      <td>Bouvet Island (Bouvetoya)</td>
    </tr>
    <tr>
      <th rowspan="10" valign="top">R&amp;D</th>
      <th>1601509</th>
      <td>EMP1601510</td>
      <td>Amanda Osborne</td>
      <td>Research Scientist</td>
      <td>2024-03-26</td>
      <td>2024</td>
      <td>Lake Melinda, Panama</td>
      <td>5</td>
      <td>1</td>
      <td>Active</td>
      <td>On-site</td>
      <td>1199995</td>
      <td>Panama</td>
    </tr>
    <tr>
      <th>1870413</th>
      <td>EMP1870414</td>
      <td>William Moore</td>
      <td>Product Developer</td>
      <td>2020-12-30</td>
      <td>2020</td>
      <td>Oscarville, Greece</td>
      <td>2</td>
      <td>4</td>
      <td>Resigned</td>
      <td>On-site</td>
      <td>1199950</td>
      <td>Greece</td>
    </tr>
    <tr>
      <th>1992769</th>
      <td>EMP1992770</td>
      <td>Whitney Guzman</td>
      <td>Lab Technician</td>
      <td>2020-09-24</td>
      <td>2020</td>
      <td>East Joshuahaven, Northern Mariana Islands</td>
      <td>2</td>
      <td>4</td>
      <td>Active</td>
      <td>Remote</td>
      <td>1199943</td>
      <td>Northern Mariana Islands</td>
    </tr>
    <tr>
      <th>1143137</th>
      <td>EMP1143138</td>
      <td>Jeremy Buchanan</td>
      <td>Lab Technician</td>
      <td>2021-04-14</td>
      <td>2021</td>
      <td>Davidberg, Guernsey</td>
      <td>4</td>
      <td>4</td>
      <td>Active</td>
      <td>Remote</td>
      <td>1199936</td>
      <td>Guernsey</td>
    </tr>
    <tr>
      <th>1608754</th>
      <td>EMP1608755</td>
      <td>Rachel Pierce</td>
      <td>Research Scientist</td>
      <td>2020-02-07</td>
      <td>2020</td>
      <td>Port Daniel, France</td>
      <td>3</td>
      <td>5</td>
      <td>Terminated</td>
      <td>On-site</td>
      <td>1199936</td>
      <td>France</td>
    </tr>
    <tr>
      <th>1452254</th>
      <td>EMP1452255</td>
      <td>Todd Rowe</td>
      <td>Product Developer</td>
      <td>2019-03-01</td>
      <td>2019</td>
      <td>Garyfort, France</td>
      <td>3</td>
      <td>6</td>
      <td>Active</td>
      <td>Remote</td>
      <td>1199934</td>
      <td>France</td>
    </tr>
    <tr>
      <th>1882072</th>
      <td>EMP1882073</td>
      <td>John Shepard</td>
      <td>Product Developer</td>
      <td>2024-05-22</td>
      <td>2024</td>
      <td>Crawfordburgh, Tajikistan</td>
      <td>1</td>
      <td>1</td>
      <td>Active</td>
      <td>Remote</td>
      <td>1199921</td>
      <td>Tajikistan</td>
    </tr>
    <tr>
      <th>943039</th>
      <td>EMP0943040</td>
      <td>David Obrien</td>
      <td>Research Scientist</td>
      <td>2025-07-21</td>
      <td>2025</td>
      <td>Coxland, Christmas Island</td>
      <td>4</td>
      <td>0</td>
      <td>Resigned</td>
      <td>Remote</td>
      <td>1199919</td>
      <td>Christmas Island</td>
    </tr>
    <tr>
      <th>137313</th>
      <td>EMP0137314</td>
      <td>Thomas Bautista</td>
      <td>Research Scientist</td>
      <td>2021-01-02</td>
      <td>2021</td>
      <td>Lake Codyside, Luxembourg</td>
      <td>2</td>
      <td>4</td>
      <td>Active</td>
      <td>On-site</td>
      <td>1199917</td>
      <td>Luxembourg</td>
    </tr>
    <tr>
      <th>196679</th>
      <td>EMP0196680</td>
      <td>Karen Lewis</td>
      <td>Research Scientist</td>
      <td>2022-04-26</td>
      <td>2022</td>
      <td>Humphreyberg, Belgium</td>
      <td>4</td>
      <td>3</td>
      <td>Resigned</td>
      <td>Remote</td>
      <td>1199911</td>
      <td>Belgium</td>
    </tr>
    <tr>
      <th rowspan="10" valign="top">Sales</th>
      <th>1729875</th>
      <td>EMP1729876</td>
      <td>Hector Love</td>
      <td>Business Development Manager</td>
      <td>2020-01-02</td>
      <td>2020</td>
      <td>West Jeanettefurt, Samoa</td>
      <td>2</td>
      <td>5</td>
      <td>Active</td>
      <td>Remote</td>
      <td>1799983</td>
      <td>Samoa</td>
    </tr>
    <tr>
      <th>3493</th>
      <td>EMP0003494</td>
      <td>Tracy Hill</td>
      <td>Business Development Manager</td>
      <td>2017-07-23</td>
      <td>2017</td>
      <td>Stephenmouth, Uruguay</td>
      <td>5</td>
      <td>8</td>
      <td>Active</td>
      <td>On-site</td>
      <td>1799975</td>
      <td>Uruguay</td>
    </tr>
    <tr>
      <th>161163</th>
      <td>EMP0161164</td>
      <td>Mark Mccann</td>
      <td>Business Development Manager</td>
      <td>2025-06-09</td>
      <td>2025</td>
      <td>Jennifermouth, Albania</td>
      <td>4</td>
      <td>0</td>
      <td>Active</td>
      <td>On-site</td>
      <td>1799975</td>
      <td>Albania</td>
    </tr>
    <tr>
      <th>50430</th>
      <td>EMP0050431</td>
      <td>Christine Wood</td>
      <td>Business Development Manager</td>
      <td>2021-12-05</td>
      <td>2021</td>
      <td>Heatherfort, Dominica</td>
      <td>3</td>
      <td>3</td>
      <td>Active</td>
      <td>On-site</td>
      <td>1799923</td>
      <td>Dominica</td>
    </tr>
    <tr>
      <th>339734</th>
      <td>EMP0339735</td>
      <td>Sarah Watson</td>
      <td>Business Development Manager</td>
      <td>2021-04-05</td>
      <td>2021</td>
      <td>Howellshire, Reunion</td>
      <td>5</td>
      <td>4</td>
      <td>Active</td>
      <td>On-site</td>
      <td>1799923</td>
      <td>Reunion</td>
    </tr>
    <tr>
      <th>86194</th>
      <td>EMP0086195</td>
      <td>Gabrielle Phelps</td>
      <td>Business Development Manager</td>
      <td>2015-11-23</td>
      <td>2015</td>
      <td>New Michaelshire, Central African Republic</td>
      <td>4</td>
      <td>9</td>
      <td>Resigned</td>
      <td>Remote</td>
      <td>1799913</td>
      <td>Central African Republic</td>
    </tr>
    <tr>
      <th>1116580</th>
      <td>EMP1116581</td>
      <td>Kimberly Mullen</td>
      <td>Business Development Manager</td>
      <td>2025-01-09</td>
      <td>2025</td>
      <td>Welchberg, Uruguay</td>
      <td>3</td>
      <td>0</td>
      <td>Resigned</td>
      <td>On-site</td>
      <td>1799903</td>
      <td>Uruguay</td>
    </tr>
    <tr>
      <th>1760918</th>
      <td>EMP1760919</td>
      <td>Christopher Farmer</td>
      <td>Business Development Manager</td>
      <td>2013-01-12</td>
      <td>2013</td>
      <td>West Mark, Dominica</td>
      <td>4</td>
      <td>12</td>
      <td>Retired</td>
      <td>On-site</td>
      <td>1799881</td>
      <td>Dominica</td>
    </tr>
    <tr>
      <th>1878661</th>
      <td>EMP1878662</td>
      <td>Margaret Gardner</td>
      <td>Business Development Manager</td>
      <td>2025-04-23</td>
      <td>2025</td>
      <td>Gentryburgh, Serbia</td>
      <td>1</td>
      <td>0</td>
      <td>Active</td>
      <td>On-site</td>
      <td>1799877</td>
      <td>Serbia</td>
    </tr>
    <tr>
      <th>1333220</th>
      <td>EMP1333221</td>
      <td>Benjamin Jones</td>
      <td>Business Development Manager</td>
      <td>2017-11-14</td>
      <td>2017</td>
      <td>East Marissa, Slovenia</td>
      <td>1</td>
      <td>7</td>
      <td>Resigned</td>
      <td>Remote</td>
      <td>1799858</td>
      <td>Slovenia</td>
    </tr>
  </tbody>
</table>
</div>




```python
dept_counts = df.groupby('Department')['Status'].agg(total_emp = 'count', resigned = lambda x : (x=='Resigned').sum())
dept_counts

```




<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>total_emp</th>
      <th>resigned</th>
    </tr>
    <tr>
      <th>Department</th>
      <th></th>
      <th></th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>Finance</th>
      <td>199873</td>
      <td>40238</td>
    </tr>
    <tr>
      <th>HR</th>
      <td>159119</td>
      <td>31736</td>
    </tr>
    <tr>
      <th>IT</th>
      <td>601042</td>
      <td>119852</td>
    </tr>
    <tr>
      <th>Marketing</th>
      <td>240081</td>
      <td>47793</td>
    </tr>
    <tr>
      <th>Operations</th>
      <td>300095</td>
      <td>59397</td>
    </tr>
    <tr>
      <th>R&amp;D</th>
      <td>99759</td>
      <td>19919</td>
    </tr>
    <tr>
      <th>Sales</th>
      <td>400031</td>
      <td>79725</td>
    </tr>
  </tbody>
</table>
</div>



### **16.Identify departments with the highest attrition rate (Resigned %).**


```python
dept_counts['attrition_rate_%'] = (dept_counts['resigned'] / dept_counts['total_emp'])*100
dept_counts
```




<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>total_emp</th>
      <th>resigned</th>
      <th>attrition_rate_%</th>
    </tr>
    <tr>
      <th>Department</th>
      <th></th>
      <th></th>
      <th></th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>Finance</th>
      <td>199873</td>
      <td>40238</td>
      <td>20.131784</td>
    </tr>
    <tr>
      <th>HR</th>
      <td>159119</td>
      <td>31736</td>
      <td>19.944821</td>
    </tr>
    <tr>
      <th>IT</th>
      <td>601042</td>
      <td>119852</td>
      <td>19.940703</td>
    </tr>
    <tr>
      <th>Marketing</th>
      <td>240081</td>
      <td>47793</td>
      <td>19.907031</td>
    </tr>
    <tr>
      <th>Operations</th>
      <td>300095</td>
      <td>59397</td>
      <td>19.792732</td>
    </tr>
    <tr>
      <th>R&amp;D</th>
      <td>99759</td>
      <td>19919</td>
      <td>19.967121</td>
    </tr>
    <tr>
      <th>Sales</th>
      <td>400031</td>
      <td>79725</td>
      <td>19.929705</td>
    </tr>
  </tbody>
</table>
</div>




```python
# Sort by attrition rate (Descending Order)

dept_counts.sort_values('attrition_rate_%', ascending=False)
```




<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>total_emp</th>
      <th>resigned</th>
      <th>attrition_rate_%</th>
    </tr>
    <tr>
      <th>Department</th>
      <th></th>
      <th></th>
      <th></th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>Finance</th>
      <td>199873</td>
      <td>40238</td>
      <td>20.131784</td>
    </tr>
    <tr>
      <th>R&amp;D</th>
      <td>99759</td>
      <td>19919</td>
      <td>19.967121</td>
    </tr>
    <tr>
      <th>HR</th>
      <td>159119</td>
      <td>31736</td>
      <td>19.944821</td>
    </tr>
    <tr>
      <th>IT</th>
      <td>601042</td>
      <td>119852</td>
      <td>19.940703</td>
    </tr>
    <tr>
      <th>Sales</th>
      <td>400031</td>
      <td>79725</td>
      <td>19.929705</td>
    </tr>
    <tr>
      <th>Marketing</th>
      <td>240081</td>
      <td>47793</td>
      <td>19.907031</td>
    </tr>
    <tr>
      <th>Operations</th>
      <td>300095</td>
      <td>59397</td>
      <td>19.792732</td>
    </tr>
  </tbody>
</table>
</div>



## Reference
This output was based on the youtube tutorial of 
[Data Science Lovers](https://www.youtube.com/watch?v=fykrwQD3HR4)
