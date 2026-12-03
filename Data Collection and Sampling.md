# **Chapter 3: Data Collection and Sampling**

## **3.1 What is Data Collection?**

Data Collection is the process of gathering information from different sources for analysis.

**Example:** Collecting customer details, sales records, and product information for business analysis.

## **3.2 Data Collection Methods**

There are two main methods:

| Method                    | Meaning                  | Example                            |
| ------------------------- | ------------------------ | ---------------------------------- |
| Primary Data Collection   | Collecting data directly | Survey, Interview                  |
| Secondary Data Collection | Using existing data      | Reports, Websites, Government Data |

### **Primary Data Collection Techniques**

1. **Survey:** Collecting information through questionnaires.
2. **Interview:** Asking questions directly.
3. **Observation:** Recording activities or behaviour.
4. **Experiment:** Collecting data through controlled testing.
5. **Focus Group:** Collecting opinions from a selected group.

## **3.3 Data Sources**

| Source     | Example                    |
| ---------- | -------------------------- |
| Government | Census, Economic Survey    |
| Business   | Sales and Customer Records |
| Websites   | E-commerce websites        |
| Research   | Research papers            |
| APIs       | Weather and financial data |
| Databases  | MySQL, SQL Server          |

## **3.4 Population and Sampling Frame**

**Population:** The complete group we want to study.

**Sampling Frame:** The actual list of population members from which we select a sample.

**Example:**

A college has 1,000 students.

- Population = All 1,000 students.
- Sampling Frame = Official student registration list.
- Sample = 100 selected students.

## **3.5 Sampling Techniques**

Sampling techniques are methods used to select samples from a population.

They are divided into two categories.

**Sampling Techniques**

**Probability Sampling**

Known, non-zero selection probabilities

**Non-Probability Sampling**

Selection probabilities are not known

### **A. Probability Sampling**

Every population member has a known, non-zero chance of selection.

**1. Simple Random Sampling**

Every member has an equal chance of selection.

Example: Randomly selecting 50 students from 500 students.

**2. Systematic Sampling**

Select members at regular intervals after a starting point.

Example: Selecting every 10th customer from a list.

**3. Stratified Sampling**

Divide the population into groups (strata) and select samples from each group.

Example: Selecting students separately from Science, Commerce, and Arts.

**4. Cluster Sampling**

Divide the population into clusters and randomly select entire clusters.

Example: Randomly selecting 5 schools from 50 schools and surveying their students.

**5. Multistage Sampling**

Select samples in multiple stages.

Example: Select states → districts → schools → students.

### **B. Non-Probability Sampling**

Selection is based on convenience, judgment, or other non-random methods.

**1. Convenience Sampling**

Select people who are easily available.

Example: Surveying students present in a classroom.

**2. Quota Sampling**

Select a fixed number of people from different categories.

Example: Surveying 50 male and 50 female customers.

**3. Purposive Sampling**

Select people based on specific knowledge or characteristics.

Example: Interviewing experienced Data Scientists.

**4. Snowball Sampling**

Existing participants help identify additional participants.

Example: Finding people from a difficult-to-reach professional community.

### **Sampling Techniques Comparison**

| Technique     | Selection Method          |
| ------------- | ------------------------- |
| Simple Random | Random selection          |
| Systematic    | Fixed intervals           |
| Stratified    | Samples from each group   |
| Cluster       | Randomly selected groups  |
| Multistage    | Multiple selection stages |
| Convenience   | Easily available people   |
| Quota         | Fixed category numbers    |
| Purposive     | Researcher's judgment     |
| Snowball      | Participant referrals     |

## **3.6 Sampling Bias**

Sampling Bias occurs when the selected sample does not properly represent the target population.

**Example:** A college surveys only toppers to understand the average performance of all students.

The sample is biased because weaker and average students are excluded.

## **3.7 Selection Bias**

Selection Bias occurs when the method of selecting participants systematically favours certain individuals or groups.

**Example:** An online shopping survey is shared only with premium customers. Budget customers are excluded.

## **3.8 Non-Response Bias**

Non-Response Bias occurs when people selected for a survey do not respond, and their characteristics differ from those who respond.

**Example:** Customers who had a bad shopping experience may be less likely to answer a feedback survey.

## **3.9 Sampling Error**

Sampling Error is the difference between a sample result and the actual population value due to selecting only a sample.

**Example:**

- Actual population average salary = ₹40,000
- Sample average salary = ₹38,000
- Sampling Error = ₹2,000

Sampling error is different from mistakes in data collection or measurement.

## **3.10 Sample Size Determination**

Sample Size refers to the number of observations selected from a population.

Important factors:

1. Population size
2. Confidence level
3. Margin of error
4. Population variability
5. Sampling method

**Common formula for estimating sample size for a population proportion:**

\\[ n_0=\frac{Z^2p(1-p)}{E^2} \\]

Where:

- \\(n_0\\) = Required sample size
- \\(Z\\) = Z-value for confidence level
- \\(p\\) = Expected population proportion
- \\(E\\) = Margin of error

## **3.11 Central Limit Theorem (Introduction)**

The Central Limit Theorem (CLT) states that, under suitable conditions, the sampling distribution of the sample mean approaches a normal distribution as the sample size becomes sufficiently large.

**Example:**

A company has thousands of customers. We repeatedly select random samples of 100 customers and calculate their average spending.

The distribution of these sample averages tends towards a normal distribution under the CLT conditions.

We will study CLT in detail in the Probability Distributions chapter.

# **Chapter 3: Questions and Answers**

**Q1. What is Data Collection?**

The process of gathering information for analysis.

**Q2. What is a Sampling Frame?**

A list of population members from which a sample is selected.

**Q3. What are the two main categories of Sampling?**

Probability and Non-Probability Sampling.

**Q4. What is Simple Random Sampling?**

Selecting members randomly so each has an equal chance of selection.

**Q5. What is Stratified Sampling?**

Dividing a population into groups and selecting samples from each group.

**Q6. What is Cluster Sampling?**

Randomly selecting entire groups from a population.

**Q7. What is Sampling Bias?**

When a sample does not properly represent the target population.

**Q8. What is Non-Response Bias?**

Bias caused when selected participants do not respond and differ from respondents.

**Q9. What is Sampling Error?**

The difference between a sample estimate and the actual population value due to sampling.

**Q10. What is Sample Size?**

The number of observations included in a sample.

**Q11. What is the Central Limit Theorem?**

A theorem explaining why the sampling distribution of the sample mean approaches normality under suitable conditions as sample size increases.

Chapter 3 Completed

**Next Chapter: Chapter 4 – Measures of Central Tendency**
