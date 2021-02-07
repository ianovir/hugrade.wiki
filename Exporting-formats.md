Hugrade was born to easily design a graph and export it for development and analysis in different file formats.

## GML

Graph modelling language is a standard hierarchical ASCII-based format, read [here](https://en.wikipedia.org/wiki/Graph_Modelling_Language) for more info.

To export in GML file format go to `File>Export>GML` in the main window.


## CSV (transition matrix)
A transition matrix can be exported as comma separated values, describing the edges' weights:

```
A,B,C,E,D,F
0.0000,1.0000,0.0000,1.0000,1.0000,0.0000
0.0000,0.0000,0.0000,1.0000,1.0000,0.0000
1.0000,1.0000,1.0000,0.0000,0.0000,0.0000
0.0000,0.0000,0.0000,0.0000,0.0000,1.0000
0.0000,0.0000,0.0000,1.0000,0.0000,1.0000
0.0000,0.0000,0.0000,0.0000,0.0000,0.0000
```

To export in CSV file format go to `Export>.csv` from the Transition matrix view.

## TXT
Transition matrix can be exported as TXT file. 

Graph is formatted as follows:
- first row will contain an int, representing the number of nodes N in the graph;
- next N rows will contain the names of the nodes;
- next row will contain an int, representing the number of edges E in the graph;
- next E rows till contain the edges' information, formatted as `origin_node_id destination_node_id weight`.

```
6
A
B
C
E
D
F
11
2 1 1.0000
2 0 1.0000
2 2 1.0000
0 3 1.0000
1 4 1.0000
1 3 1.0000
0 4 1.0000
3 5 1.0000
4 5 1.0000
0 1 1.0000
4 3 1.0000
```

To export in TXT file format go to `Export>.txt` from the Transition matrix view.

## Native XGP
Hugrade saves graph project in a custom format .XGP, that is basically a marshalling of the `com.ianovir.hugrade.core.models.Graph` class with the Google [gson](https://github.com/google/gson) library.