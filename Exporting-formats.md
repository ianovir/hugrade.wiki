Hugrade was born to easily design a graph and export it for development and analysis in different file formats.

## GML

Graph modelling language is a standard hierarchical ASCII-based format, read [here](https://en.wikipedia.org/wiki/Graph_Modelling_Language) for more info.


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
Transition matrxi can be exported as 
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


## Native XGP