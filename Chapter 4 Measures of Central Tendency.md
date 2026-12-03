# **Chapter 4: Measures of Central Tendency**

## **4.1 What is Central Tendency?**

Central tendency helps us find the **central or typical value** of a dataset.

In Data Science, we use it to understand large datasets with a single representative value.

**Practical Example:**

A company records the daily sales of a shop:

| Day       | Sales (₹) |
| --------- | --------- |
| Monday    | 2,000     |
| Tuesday   | 3,000     |
| Wednesday | 2,500     |
| Thursday  | 4,000     |
| Friday    | 3,500     |

Instead of analysing every value, we can calculate one central value to understand the shop's typical daily sales.

The main measures are:

- Mean
- Median
- Mode
- Weighted Mean
- Geometric Mean
- Harmonic Mean
- Trimmed Mean

## **4.2 Arithmetic Mean**

**Mean = Sum of all values ÷ Number of values**

Formula:

\\[ \bar{x}=\frac{\sum x}{n} \\]

**Practical Example: Average Monthly Sales**

| Month    | Sales (₹) |
| -------- | --------- |
| January  | 10,000    |
| February | 15,000    |
| March    | 20,000    |
| April    | 25,000    |
| May      | 30,000    |

Calculation:

\\[ Mean=\frac{10000+15000+20000+25000+30000}{5} \\]

\\[ Mean=20,000 \\]

**Result:** The average monthly sales are ₹20,000.

**Python:**

```
sales = [10000, 15000, 20000, 25000, 30000]average = sum(sales) / len(sales)print("Average Sales:", average)
```

Output:

```
Average Sales: 20000.0
```

**Limitation:** Mean is affected by extremely high or low values.

Practical example:

```
salary = [20000, 22000, 25000, 28000, 200000]print(sum(salary) / len(salary))
```

The average salary becomes ₹59,000, which does not represent most employees' salaries.

This is why we also use the median.

## **4.3 Median**

Median is the **middle value** when data is arranged in ascending or descending order.

**Example 1: Odd Number of Values**

```
salary = [20000, 25000, 30000, 35000, 40000]
```

Middle value = ₹30,000

**Example 2: Even Number of Values**

```
salary = [20000, 25000, 30000, 35000]
```

\\[ Median=\frac{25000+30000}{2}=27500 \\]

**Practical Example: Employee Salary**

| Employee | Salary (₹) |
| -------- | ---------- |
| A        | 20,000     |
| B        | 22,000     |
| C        | 25,000     |
| D        | 28,000     |
| E        | 2,00,000   |

- Mean = ₹59,000
- Median = ₹25,000

**Conclusion:** Median is more suitable when the dataset contains extreme values.

**Python:**

```
import statisticssalary = [20000, 22000, 25000, 28000, 200000]print("Median:", statistics.median(salary))
```

Output:

```
Median: 25000
```

## **4.4 Mode**

Mode is the value that appears most frequently in a dataset.

**Practical Example: Most Sold Product**

| Product  | Units Sold |
| -------- | ---------- |
| Laptop   | 15         |
| Mouse    | 40         |
| Keyboard | 25         |
| Mouse    | 40         |
| Mouse    | 40         |
| Monitor  | 10         |

For this example, consider the transaction-level product data:

```
products = [    "Laptop",    "Mouse",    "Keyboard",    "Mouse",    "Mouse",    "Monitor"]
```

**Mode = Mouse**

It is the most frequently occurring product.

**Python:**

```
import statisticsproducts = ["Laptop", "Mouse", "Keyboard",            "Mouse", "Mouse", "Monitor"]print(statistics.mode(products))
```

Output:

```
Mouse
```

**Applications:**

- Most purchased product
- Most common customer age group
- Most popular payment method
- Most frequently occurring category

## **4.5 Weighted Mean**

Weighted mean is used when different values have different levels of importance.

Formula:

\\[ Weighted\ Mean=\frac{\sum (x \times w)}{\sum w} \\]

Where:

- \\(x\\) = Value
- \\(w\\) = Weight

**Practical Example: Student Result**

A student receives the following marks:

| Subject | Marks | Weight |
| ------- | ----- | ------ |
| Excel   | 80    | 2      |
| SQL     | 70    | 3      |
| Python  | 90    | 5      |

Calculation:

\\[ =\frac{(80\times2)+(70\times3)+(90\times5)}{2+3+5} \\]

\\[ =\frac{820}{10}=82 \\]

Weighted Average = 82

**Python:**

```
marks = [80, 70, 90]weights = [2, 3, 5]weighted_mean = sum(    m * w for m, w in zip(marks, weights)) / sum(weights)print(weighted_mean)
```

Output:

```
82.0
```

**Applications:**

- Student grading
- Portfolio returns
- Customer ratings
- Overall performance scores

## **4.6 Geometric Mean**

Geometric mean is useful for calculating average growth rates and compound returns.

Formula:

\\[ GM=\sqrt[n]{x_1\times x_2\times...\times x_n} \\]

**Practical Example: Business Growth**

A company's sales growth:

| Year   | Growth |
| ------ | ------ |
| Year 1 | 10%    |
| Year 2 | 20%    |
| Year 3 | 30%    |

Convert growth rates into growth factors:

- 10% = 1.10
- 20% = 1.20
- 30% = 1.30

\\[ GM=(1.10\times1.20\times1.30)^{1/3} \\]

Average growth rate:

\\[ GM-1 \approx 19.7\\% \\]

**Result:** The compound average annual growth rate is approximately 19.7%.

**Python:**

```
import statisticsgrowth = [1.10, 1.20, 1.30]gm = statistics.geometric_mean(growth)print("Average Growth:", (gm - 1) * 100)
```

Output:

```
Average Growth: 19.7...
```

## **4.7 Harmonic Mean**

Harmonic mean is useful when calculating average rates, especially when the same distance or quantity is covered at different speeds.

Formula:

\\[ HM=\frac{n}{\sum \frac{1}{x}} \\]

**Practical Example: Average Speed**

A person travels:

- First 60 km at 30 km/hour.
- Next 60 km at 60 km/hour.

Calculation:

\\[ HM=\frac{2}{\frac{1}{30}+\frac{1}{60}} \\]

\\[ HM=40\ km/hour \\]

**Result:** Average speed = 40 km/hour.

**Python:**

```
import statisticsspeeds = [30, 60]print(statistics.harmonic_mean(speeds))
```

Output:

```
40
```

## **4.8 Trimmed Mean**

Trimmed mean is calculated by removing a certain percentage of the smallest and largest values before calculating the mean.

It helps reduce the effect of extreme values.

**Practical Example: Employee Salaries**

```
salary = [20000, 22000, 25000, 28000, 30000, 500000]
```

The ₹5,00,000 salary is much higher than the other salaries.

For a 20% trimmed mean, remove the lowest and highest 20% of values.

Remaining values:

```
22000, 25000, 28000, 30000
```

Trimmed mean:

\\[ =\frac{22000+25000+28000+30000}{4} \\]

\\[ =26250 \\]

**Python:**

```
from scipy.stats import trim_meansalary = [20000, 22000, 25000, 28000, 30000, 500000]result = trim_mean(salary, 0.20)print(result)
```

Output:

```
26500.0
```

Here, SciPy trims 20% from each end, based on the sorted observations. With six observations, it removes one value from each end.

## **4.9 Relationship Between Mean, Median and Mode**

Mean, median and mode help us understand the shape of a dataset.

| Distribution | Relationship         |
| ------------ | -------------------- |
| Symmetrical  | Mean ≈ Median ≈ Mode |
| Right Skewed | Mean > Median > Mode |
| Left Skewed  | Mean < Median < Mode |

**Practical Example: Salary Distribution**

[1.5. Skew — Introduction to Statistics and Data Science](https://images.openai.com/static-rsc-4/LsdG1WD_EHZ98OhXC2uJlgE_EiPTHH_Yh_SJSRx_Bw4fk8F3TkOf3b6p-EEgFvCQH6mCFN7NqIWYrPgg0CgaCd9GSQxQ_hAHVUka7tmSJ6C24XqTDT-wCrU9txpqGab9L4kIP4G25_hS8nc3NnM7x-KFglMYdRV216fZeMmrRe0?purpose=inline)

[jillxoreilly.github.io](https://jillxoreilly.github.io/StatsCourseBook_2024/1.1_DescribingData/1.1.5_Skew.html?utm_source=chatgpt.com)

When a few employees earn extremely high salaries, the distribution becomes right-skewed.

In this situation:

- Mean increases.
- Median is less affected.
- Mode represents the most frequent salary value.

## **4.10 Choosing the Correct Measure**

| Situation                           | Recommended Measure |
| ----------------------------------- | ------------------- |
| Average student marks               | Mean                |
| Employee salary with extreme values | Median              |
| Most popular product                | Mode                |
| Different subject weightage         | Weighted Mean       |
| Average business growth             | Geometric Mean      |
| Average speed over equal distances  | Harmonic Mean       |
| Dataset with extreme values         | Trimmed Mean        |

# **Practical Assignment**

Use the following employee salary dataset:

```
salary = [    18000, 20000, 22000, 22000, 25000,    28000, 30000, 32000, 35000, 150000]
```

**Tasks:**

1. Calculate mean salary.
2. Calculate median salary.
3. Find the mode.
4. Calculate the trimmed mean (20%).
5. Compare mean and median.
6. Identify whether the dataset contains an extreme value.
7. Decide which measure best represents the typical employee salary.

## **Chapter 4: Questions and Answers**

**Q1. Which measure is affected most by extreme values?**

Answer: Mean.

**Q2. Which measure is suitable for salary data with extreme values?**

Answer: Median.

**Q3. Which measure identifies the most frequently occurring value?**

Answer: Mode.

**Q4. When do we use weighted mean?**

Answer: When different observations have different importance or weights.

**Q5. Which measure is useful for compound growth?**

Answer: Geometric Mean.

**Q6. Which measure is useful for average speed over equal distances?**

Answer: Harmonic Mean.

**Q7. What is the purpose of trimmed mean?**

Answer: To reduce the influence of extreme values.

Chapter 4 Completed

**Next Chapter: Chapter 5 – Measures of Dispersion**

We will use practical datasets to understand how spread out the data is, using Range, Variance, Standard Deviation, IQR and Coefficient of Variation.
