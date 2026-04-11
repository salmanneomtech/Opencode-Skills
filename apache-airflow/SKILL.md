# Apache Airflow

Expert guidance for Apache Airflow - workflow orchestration.

## Installation

```bash
pip install apache-airflow
# Or with extras
pip install apache-airflow[postgres,mysql,s3]
```

## Core Concepts

### DAG Structure

```python
from datetime import datetime
from airflow import DAG
from airflow.operators.python import PythonOperator

with DAG(
    "my_dag",
    start_date=datetime(2024, 1, 1),
    schedule_interval="@daily",
) as dag:
    
    task1 = PythonOperator(
        task_id="extract",
        python_callable=extract_data
    )
    
    task2 = PythonOperator(
        task_id="transform",
        python_callable=transform_data
    )
    
    task3 = PythonOperator(
        task_id="load",
        python_callable=load_data
    )
    
    task1 >> task2 >> task3
```

### Operators

```python
from airflow.operators.bash import BashOperator
from airflow.operators.python import PythonOperator, BranchPythonOperator
from airflow.operators.empty import EmptyOperator

# Bash
BashOperator(task_id="run_script", bash_command="python script.py")

# Python
def my_function(**context):
    print("Hello!")

PythonOperator(task_id="py_task", python_callable=my_function)

# Branch (conditional)
def decide_path(**context):
    return "branch_a" if condition else "branch_b"

BranchPythonOperator(task_id="branch", python_callable=decide_path)
```

### TaskFlow API (Modern)

```python
from airflow.decorators import task, dag

@dag(start_date=datetime(2024, 1, 1), schedule_interval="@daily")
def etl_pipeline():
    
    @task
    def extract():
        return {"data": [1, 2, 3]}
    
    @task
    def transform(data):
        return [x * 2 for x in data["data"]]
    
    @task
    def load(result):
        print(f"Loaded: {result}")
    
    load(transform(extract()))
```

### XCom (Cross-Task Communication)

```python
# Push value
def push_value(**context):
    context["ti"].xcom_push(key="my_key", value="my_value")

# Pull value
def pull_value(**context):
    value = context["ti"].xcom_pull(key="my_key", task_ids="push_task")

# Direct in TaskFlow
@task
def task_a():
    return {"data": "hello"}

@task
def task_b(data):
    return f"Received: {data}"

task_b(task_a())
```

### Sensors

```python
from airflow.sensors.filesystem import FileSensor
from airflow.sensors.python import PythonSensor

# Wait for file
FileSensor(task_id="wait_file", filepath="/path/to/file")

# Custom condition
PythonSensor(task_id="check_condition", python_callable=check_fn)
```

### Hooks

```python
from airflow.hooks.postgres_hook import PostgresHook
from airflow.hooks.S3_hook import S3Hook

# PostgreSQL
pg_hook = PostgresHook(postgres_conn_id="my_pg_conn")
pg_hook.get_records("SELECT * FROM table")

# S3
s3_hook = S3Hook(aws_conn_id="my_aws")
s3_hook.load_string("content", "key", bucket_name="my-bucket")
```

### Variables

```bash
# Set via CLI
airflow variables --set my_key my_value
```

```python
from airflow.models import Variable

value = Variable.get("my_key")
```

## Trigger Keywords

- "airflow"
- "dag"
- "workflow"
- "orchestration"
- "scheduler"
- "apache airflow"
- "task"

## Resources

- [Airflow Docs](https://airflow.apache.org/docs)
- [Airflow Academy](https://airflow.apache.org/academy)