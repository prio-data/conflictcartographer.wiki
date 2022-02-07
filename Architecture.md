
# Architecture

Conflict Cartographer is built as a system of services that, in general, each
accomplish specific tasks and offer their functionality to other services over
HTTP. The exception to this rule is the
[conflictcartographer](https://www.github.com/prio-data/conflictcartographer)
service, which functions more like a traditional monolithic service, with
multiple areas of functionality covered by various django apps. A
counterexample of a very specialized service is the
[ccsched](https://www.github.com/prio-data/ccsched) service which is solely
focused on offering information about time periodizations to other services.

# Composition

While conflict cartographer consists of a set of services, administrators
manage the system as a unit. This is done via 
[Docker Compose](https://docs.docker.com/compose/)
using the compose file found in 
[conflict_cartographer_compose](https://www.github.com/prio-data/conflict_cartographer_compose).


This diagram shows all of the services currently in use by Conflict
Cartographer, found in the compose file, with a list of links below:

```
             ┌───────┐
        ┌────│ccsched│──┐
        │    └───────┘  ▼
        │    ┌──────────┐
        │┌───│cc_metrics│
        ││   └──────────┘
        ││   ┌──────┐ ▲▲
        ││┌──│cc_api│─┘│
        │││  └──────┘  │
        │││  ┌──────┐  │
        │││┌─│cc_ged│──┘
        ││││ └──────┘
        ││││
        ││││
        ▼▼▼▼
 ┌────────────────────┐
 │conflictcartographer│
 └────────────────────┘
```

* [ccsched](https://www.github.com/prio-data/ccsched): Service responsible for [time-periodization](TimePeriodization)
* [cc_metrics](https://www.github.com/prio-data/cc_metrics): Service responsible for calculating and serving [evaluation metrics](Evaluation).
* [cc_api](https://www.github.com/prio-data/cc_api): Service responsible for serving data from the underlying [postgres database](DatabaseDesign)
* [cc_ged](https://www.github.com/prio-data/cc_ged): Service responsible for fetching, caching and serving UCDP GED data
* [conflictcartographer](https://www.github.com/prio-data/conflictcartographer): Django service serving multiple purposes 

In the compose file, these relationships can be seen by examining which
services are provided with the URL of which services. If a service has the URL
of another, that means that that service can communicate with, and thus
leverage the functionality exposed by, that other service. Note that this
relationship is unidirectional.

Communication between services is done over HTTP. See the
[cc_backend_lib](BackendLibrary) article for a description of the backend
library that helps facilitate this communcation.

# CC Admin

In addition to the user-facing set of services that is described above, another
set of services is used to provide admin functionality, such as for sending
emails and monitoring usage. This set of services is described using 
[Ansible](https://www.ansible.com/),
which facilitates easy and predictable deployment. The description can be found
in 
[this repository](https://github.com/prio-data/conflict_cartographer_deployments).

A big advantage to using Ansible is that the code contained in this repository
gives a full description of the systems requirements needed to run the CC Admin
services, including setting up Nginx with HTTP basic auth, installing the
correct version(s) of various packages, and setting up communication with
relevant Azure resources. 

# Azure

Conflict Cartographer uses Azure products hosting (VMs), Docker image
registries (Azure ACR), secrets management (Azure Key Vault), managed Postgres
(Azure Database for PostgreSQL) and blob storage (Azure Blob Storage).
