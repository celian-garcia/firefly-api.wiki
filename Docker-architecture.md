# Docker architecture

``` dot
digraph dockerComposeGraph {
	compound=true;
	rankdir=LR;
	ranksep=1.2;
	graph [style="filled,rounded", nodesep=0.3];

	graph [fillcolor=moccasin];
	subgraph cluster_hostports {
		node [shape=circle];
		"8080";
		"5400";
	}
	graph [fillcolor=moccasin];
	subgraph cluster_hostvolumes {
		node [shape=tab];
		"host_./init.sql" [label="./init.sql"];
	}

	subgraph cluster_composeContainers {
	graph [fillcolor=lightyellow]	subgraph cluster_server {
	graph [fillcolor=white]		{
			node [fontname="times-bold",shape=plaintext];
			"server";
		}
	}
	subgraph cluster_database {
	graph [fillcolor=white]		{
			node [fontname="times-bold",shape=plaintext];
			"database";
		}
		{
			node [shape=tab];
			"database_/docker-entrypoint-initdb.d/init.sql" [label="/docker-entrypoint-initdb.d/init.sql"];
		}
	}
	}


	"8080" -> "server" [label="8080", lhead=cluster_server];
	"5400" -> "database" [label="5432", lhead=cluster_database];
	"database_/docker-entrypoint-initdb.d/init.sql" -> "host_./init.sql";

}
```
