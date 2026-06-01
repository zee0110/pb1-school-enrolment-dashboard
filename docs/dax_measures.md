# DAX Measures — NSW School Enrolment & Capacity Dashboard

All measures sit on the `fact_enrolment` table.

```DAX
Total Enrolments = SUM(fact_enrolment[Enrolments])
```

```DAX
Current Year Enrolments =
CALCULATE(
    [Total Enrolments],
    fact_enrolment[Year] = MAX(fact_enrolment[Year])
)
```

```DAX
Prior Year Enrolments =
CALCULATE(
    [Total Enrolments],
    fact_enrolment[Year] = MAX(fact_enrolment[Year]) - 1
)
```

```DAX
YoY Growth % =
DIVIDE(
    [Current Year Enrolments] - [Prior Year Enrolments],
    [Prior Year Enrolments]
)
```

```DAX
Total Capacity =
CALCULATE(
    SUM(fact_enrolment[Capacity]),
    FILTER(fact_enrolment, fact_enrolment[Year] = MAX(fact_enrolment[Year]))
)
```

```DAX
Utilisation % =
DIVIDE(
    [Current Year Enrolments],
    [Total Capacity]
)
```

```DAX
Schools Over Capacity =
CALCULATE(
    DISTINCTCOUNT(fact_enrolment[SchoolCode]),
    FILTER(
        fact_enrolment,
        fact_enrolment[Year] = MAX(fact_enrolment[Year])
        && fact_enrolment[Enrolments] > fact_enrolment[Capacity]
    )
)
```

**Formatting:** `YoY Growth %` and `Utilisation %` are formatted as Percentage
(1 decimal place) via the Measure tools ribbon.
