# Carbon-Aware-Workload-Scheduling-Framework-for-Sustainable-Cloud-Computing
MSc dissertation code for evaluating carbon-aware cloud workload scheduling using a 2020 workload and 2024 GB hourly carbon intensity data.


## Project Overview

Cloud workloads consume electricity, and the carbon emissions associated with that electricity vary depending on when the jobs run. This project investigates whether cloud workloads can be scheduled during periods of lower grid carbon intensity while keeping job delays within acceptable limits.

The project was developed as part of my MSc Information Technology with Cloud Computing dissertation at the University of the West of Scotland.

## Research Question

Can carbon-aware scheduling reduce estimated emissions from cloud workloads, and what effect does it have on job waiting and completion times?

## Methodology

The simulation combines a 2020 workload trace with hourly grid carbon intensity data for Great Britain from 2024. The workload trace provides the jobs to schedule, while the carbon intensity data represents how the emissions associated with electricity use vary by hour.

The same workload is evaluated under different scheduling strategies, including Shortest Job First (SJF), Min-Min and two versions of a carbon-aware scheduler. SJF prioritises shorter jobs. Min-Min considers how quickly each job could finish on the available virtual machines. The carbon-aware schedulers also consider grid carbon intensity when deciding when to run jobs.

## Performance Evaluation

The comparison examines estimated carbon emissions alongside scheduling performance. A scheduler may lower emissions by moving jobs to cleaner hours, but that can also increase how long jobs wait. Comparing emissions, waiting times and completion times shows where each strategy performs well and what trade-offs it introduces.

## Scope

The experiments use simulation, so the emissions figures are estimates based on the workload, grid data and modelling assumptions. The findings show how the scheduling strategies compare under the conditions tested.

## Datasets

- **Alibaba 2020 workload trace.** This processed trace provides the jobs used to compare the scheduling algorithms. [Download the workload trace](https://github.com/HewlettPackard/sustain-cluster/blob/main/data/workload/alibaba_2020_dataset/result_df_full_year_2020.zip).
- **2024 Great Britain hourly carbon intensity.** This dataset provides the hourly grid carbon intensity values used to estimate emissions under each scheduling strategy. [View the carbon intensity dataset](https://github.com/HewlettPackard/sustain-cluster/tree/main/data/carbon_intensity/GB/2024).

## Author

Pragadeesh Vadivel  
MSc Information Technology with Cloud Computing  
University of the West of Scotland
