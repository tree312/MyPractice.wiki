# DFS / BFS
DFS는 STACK을 사용하고, BFS는 큐를 사용한다.
두 방식의 목표는 모든 정점을 한 번만 탐색하는 것.
> 따라서 탐색 여부를 확인하기 위한 CHECK배열 필요!

구현 전에 알아야 할 내용
1. 인접 행렬 
N*N 이차원 배열로 나타남
연결된 노드끼리는 1을 부여함
A[1][5] = 1 이면 1,5 노드가 연결되었다는 것!
2. 인접리스트
노드에 연결된 간선을 저장
A[1] 2 5이면 A[1] 에 연결된 노드가 2,5
A[1].ADD(노드) 이런식으로 이용
> 인접리스트가 필요한 공간만 쓰기 때문에 효율적이다.

***
# DFS
DFS는 스택을 사용하지만, 재귀를 통해 구현하는 경우도 많다.

# BFS
BFS는 큐를 이용한다.
큐에 넣음으로써 이름처럼 너비를 기준으로 탐색.
***

## 참고사이트
인접리스트로 구현한 DFS BFS
https://github.com/hotehrud/acmicpc/blob/master/algorithm/graph/1260_AdjacencyList.java
인접행렬로 구현한 DFS BFS
https://github.com/hotehrud/acmicpc/blob/master/algorithm/graph/1260_AdjacencyMatrix.java
