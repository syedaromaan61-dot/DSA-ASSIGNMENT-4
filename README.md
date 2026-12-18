DSA ASSIGNMENT 4 - UNIVERSITY/CITY INFORMATION AND NAVIGATION SYSTEM (HARIPUR)
Student Name: Syeda Ume Romaan
Roll Number: F24-0652
Assignment: ASSIGNMENT 4 - Hashing, Trees and Graph Algorithms
Course: Data Structures and Algorithms, Department of Information Technology, University of Haripur
Language: C++
PROJECT DESCRIPTION
A C++ information and navigation system for places in Haripur. Place names are stored in hash tables, numeric keys are organized in a binary search tree, roads between seven locations are modeled as a weighted undirected graph, shortest routes are found with Dijkstra's algorithm using a self-implemented binary min-heap, and course dependencies are ordered with Kahn's topological sort.
All data structures and algorithms are implemented manually using pointers and arrays. No STL containers (unordered_map, map, set, queue, priority_queue, etc.) are used for the required operations.
Every time the program starts it prints the identification banner (full name, roll number, ASSIGNMENT 4) together with the date and time read automatically from the system clock using ctime.
PERSONALIZED PARAMETERS (ROLL NO. F24-0652)
RR, T, U: 52, 5, 2
Hash table size m = 11 + (RR mod 5): 13
Hash function: h(key) = (ASCII sum + 52) mod 13
BST keys key_i = (52 + 13 x i) mod 100: 52, 65, 78, 91, 4, 17, 30, 43, 56, 69
Graph start vertex = RR mod 7: 3
Graph destination vertex = (RR + 3) mod 7: 6
IMPLEMENTED DATA STRUCTURES AND OPERATIONS
Hash table with separate chaining: insert, search, delete, display of all chains, collision marking, load factor
Hash table with linear probing: insert, display including empty positions, collision counting
Binary search tree: insert, search, delete (inorder successor), inorder, preorder and postorder traversals, smallest and largest key, height (in edges)
Graph using adjacency list: 7 locations, 13 weighted roads, BFS and DFS with neighbours visited in alphabetical order of location names
Binary min-heap: insert, extractMin, display (ties broken by smaller vertex number)
Dijkstra's algorithm: lazy insertion, predecessor array, shortest distances to all vertices, shortest path from start to destination
Kahn's topological sort: indegree calculation, array-based queue, valid ordering, cycle detection by comparing processed vertices with total vertices
MENU
1. Hash table - separate chaining
2. Hash table - linear probing
3. Binary search tree
4. Graph - adjacency list, BFS, DFS
5. Dijkstra with own min-heap
6. Topological sort and cycle detection
7. Run everything
0. Exit
COMPILATION AND RUNNING
Requires a C++ compiler such as g++ (C++11 or later).
Compile: g++ -std=c++11 -o Assignment4 Source_Code/Assignment4.cpp
Run on Windows: Assignment4.exe
Run on Linux or macOS: ./Assignment4
GRAPH DATA
The seven locations are numbered 0 to 6 in the source code (array loc). Road distances are in kilometres taken from Google Maps using driving mode, and are set in the function buildGraph() (stored in units of 0.01 km, for example 420 means 4.20 km).
SAMPLE RESULTS
Hash table: chaining produced 4 insertion collisions and linear probing produced 14 for the same 10 keys. Load factor of the chained table is 10/13 = 0.7692.
BST: inorder traversal 4 17 30 43 52 56 65 69 78 91, height 4 edges, root 52 replaced by its inorder successor 56 after deletion.
REPOSITORY STRUCTURE
DSA-Assignment-4-F24-0652/
README.md
Source_Code/Assignment4.cpp
Screenshots/ (Hash_Chaining, Hash_LinearProbing, BST, Graph_BFS_DFS, Google_Maps, Dijkstra, Topological_Sort)
Report/Assignment4_Report.pdf
