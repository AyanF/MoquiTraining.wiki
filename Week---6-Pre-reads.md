## Replication Strategies

### The Story
Since the inception of modern computers in
1945, until about 1985, computers were very
huge and costly. Additionally, there was no
way of connecting them, therefore the
computers operated independently.
In the mid-1980s, there was a major
advancement in technology which began to change the narrative . The result of this
technology advancement brought about a
system where the computers have been able to
be networked together. These machines are in
reality physically detached; this is why they
are said to form a distributed system.
Innumerable meanings of distributed systems
have been provided by researchers in
literature, none of them has been adequate
enough, and none of them in agreement with
any of the others. 

This definition brings up two distinct features
of distributed systems. The first one is that a
distributed system is a collection of
computing elements each being able to
operate freely. The other feature is
the abstraction in users believing they are
dealing with a single system

Studies have explained two benefits of the
distributed systems. These are scalability
and redundancy. Scalability, according to
various researchers is the ability to add
components into a system, redundancy, on the
other hand, is the ability to reproduce the
same results over time. 

In order to build a fault-tolerant service in the
distributed systems, data had to be into
various servers. This process has been defined
by researchers as replication


Replication is an aspect of the distributed
systems where data is copied at multiple
locations (3). This copying of data ensures
that this data is always available; secondly, it
provides fault tolerance

When building
a fault-tolerant service with replicated data and functionality, the service should produce
the same results as a non-replicated service
and should also respond despite node crash. 

### Problem Statement
- When a dsitributed system is implemented with a database, it was unable to survive crashes and certain data was missing or absent when user tried to access it.

- No acknowledgement of missing data

- In case of failure of one machine, whole system goes down  

### Types
- Active 

- Passive
One server
Linearization

Late response in failure

### Property


### Use Case

### Constraints and Limitations
Active - 
High Resource Usage

Passive - 
Increased response time in case of failure

Synchronous - 
Longer processing time, increasing with number of servers

#### Outcome
Fault tolerant and highly available system

#### KT 

## Airflow 

### Origin 

The data engineers at Airbnb were taming the entropy of the massively complex network of cron that was running critical data processes

Airflow was started in October 2014 by Maxime Beauchemin at Airbnb. It was open source from the very first commit and officially brought under the Airbnb GitHub and announced in June 2015.

When Airflow was first open-sourced by Airbnb in 2015, it took the data engineering community by storm, quickly becoming one of the most viral, widely-adopted open-source projects in the world.

They weren’t working in the context of cloud data warehouses and didn’t have the luxury of standing up a greenfield stack

And developer interfaces in Airflow evolved accordingly, leading to several unintentional limitations. For example, because Airflow was initially designed to impose a task dependency layer on top of existing cron jobs, there was no first-class support for sharing data between tasks. Additionally, writing and testing code required understanding the Airflow domain-specific language, running Airflow on your laptop, and a basic understanding of docker, virtualization, and the Airflow service architecture. In other words, writing data pipelines required users to understand the ins-and-outs of Airflow.

What accounted for much of Airflow’s initial popularity was its promise of pipelines-as-code. Expressing ETL as source-controllable code now seems like table-stakes for a workflow management system, but coming off an era that was dominated by large, vertically-integrated ETL providers and entering an era defined by cloud-native workflows

Tight feedback loops, doing code-driven workflow management in an open-source language was actually quite a disruptive proposition


### Problem Statement 

Running multiple tasks in certain order while adding dependency and scheduling.

### What is Airflow 

**Webserver**: A Flask server running with Gunicorn that serves the Airflow UI

**Scheduler**: A Daemon responsible for scheduling jobs. This is a multi-threaded Python process that determines what tasks need to be run, when they need to be run, and where they are run.

**Database**: A database where all DAG and task metadata are stored. This is typically a Postgres database, but MySQL, MsSQL, and SQLite are also supported.

**Executor** : The mechanism for running tasks. An executor is running within the scheduler whenever Airflow is operational.

### Versions & Features

1. Airflow 1.0
2. Airflow 2.0

- New UI 
Search Filters
Extra Information
Auto Refresh

- Redesigned Scheduler
Delay in task pickup 
Reduced delays  
Reduced CPU memory

- REST API 

- DAG Serialization

The new version has changed how the system server parses DAGs. In the previous version the WebServer and the Scheduler Component needed access to the DAG file. In the new version of Airflow, only the scheduler needs  access to the DAG file,the scheduler parsing DAGs only needs access to the Metadata Database, and the Web Server only needs access to Metadata. From this change we get:

High availability for the scheduler

DAG versioning

Faster DAG deployment

Lazy DAG loading 

Now the web server is stateless  

- Python Decorators to define DAGs

- Airflow 2.0. is not a monolithic. 
It was split into its core and 61 provider packages. 

### Properties

### Use Case

### Limitation

### Outcome