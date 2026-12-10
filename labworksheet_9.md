<table>
<colgroup>
<col style="width: 26%" />
<col style="width: 19%" />
<col style="width: 34%" />
<col style="width: 19%" />
</colgroup>
<thead>
<tr class="header">
<th colspan="4"><p><strong>2026 – 2027 Academic Year Fall Semester</strong></p>
<p><strong>Faculty of Engineering And Natural Sciences</strong></p>
<p><strong>Computer Engineering &amp; Software Engineering Department</strong></p>
<p><strong>CENG203 – Data Structures Lab Worksheet #9</strong></p></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><strong>Ders Kimliği /</strong> <em>Course ID:</em> <strong>30476</strong></td>
<td><strong>Şube /</strong> <em>Section:</em> <strong>1 &amp; 2</strong></td>
<td colspan="2"><strong>Cevap Kâğıdı Sayısı /</strong> <em>Number of Answer Sheet:</em></td>
</tr>
<tr class="even">
<td colspan="3"><strong>Öğrenci Adı Soyadı</strong> / <em>Student’s</em> <em>Name Surname</em>:</td>
<td><strong>Sınav Notu - Paraf /</strong> Exam Score - Initials</td>
</tr>
<tr class="odd">
<td colspan="3"><strong>Öğrenci Numarası</strong> / <em>Student’s Number:</em></td>
<td rowspan="2"></td>
</tr>
<tr class="even">
<td colspan="3"><strong>Öğrenci İmzası</strong> / <em>Student’s Signature:</em></td>
</tr>
</tbody>
</table>

| **Deney Tarihi /** *Lab Date:* **10.12.2026**  |       |       | **Deney Süresi /** *Lab* *Duration:* **120 minutes** |       |       |       |       |
|------------------------------------------------|-------|-------|------------------------------------------------------|-------|-------|-------|-------|
| **Soru Numarası /** *Numbers of the Questions* | **1** | **2** | **3**                                                | **4** | **5** | **6** | **7** |
| **Alınan Not /** *Scored Points*               |       |       |                                                      |       |       |       |       |

*\*The point for each question must be stated next to the question.*

# **PART A – GET READY (≈ 15 min)**

This week is about **graphs**: a set of vertices and the edges between them – roads between cities, prerequisites between courses, links between web pages. A tree (Week 6) is a special graph; a general graph may have cycles, directions and several ways from one vertex to another. You store a graph as **adjacency lists** – one std::list per vertex, as in Week 8 – compare it with the **adjacency matrix**, find cycles with a depth-first search and put dependencies into a valid order with a **topological sort**. The rules do not change: one solution, one project, one main(), one folder per topic, one test function per week, commit and push at the end.

**A.1 Quick Notes – Mistakes We Keep Seeing**

Read this table before you ask for help.

| **What you see**                                                                                                                                               | **Cause**                                                                                                                                                                                                   | **Fix**                                                                                                                                                     |
|----------------------------------------------------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Unable to start program '…\x64\Debug\CENG203_Lab.exe'. The system cannot find the file specified.                                                              | There is no .exe: the last build failed, you never built, or you ran Clean. The dialog “There were build errors. Would you like to continue and run the last successful build?” means the same.             | Answer **No**. View → Error List, fix the **first** error, build (Ctrl+Shift+B) until the Output window says 1 succeeded, then run.                         |
| Toolbar shows Select Startup Item…; no Local Windows Debugger.                                                                                                 | Solution Explorer is in **Folder View**. No project is loaded.                                                                                                                                              | Solution Explorer toolbar → Switch Views (⇄) → CENG203_Lab.sln (.slnx in newer versions).                                                                   |
| error LNK2019: unresolved external symbol "public: bool \_\_cdecl Graph::addEdge(int,int)" … – or the same for runWeek09, Graph::hasCycle …                    | Week09.cpp or Graph.cpp is on disk but **not in the project**, so it is never compiled; or a body is missing / misspelled – for example bool hasCycle() const without Graph:: in front.                     | Show All Files → right-click the greyed file or folder → **Include In Project** → File → **Save All** → build. The Output window must list every .cpp.      |
| Build succeeds but your new code never runs, or LNK2019 stays after Include In Project; Solution Explorer shows the file but the Output window never lists it. | The file is missing from the \<ItemGroup\> of CENG203_Lab.vcxproj – the project was not saved, or the entry sits only in the .filters file.                                                                 | Section **A.2**: check and repair the project file by hand.                                                                                                 |
| error LNK2005: main already defined in main.obj                                                                                                                | A second file with its own main() is in the project – a small test program for the graph, or an example from the internet. One project is **one** program and has **one** main().                           | Turn that main() into a normal function, call it from runWeek09(), and remove the extra file from the project.                                              |
| error C2511: 'bool Graph::hasEdge(int,int)': overloaded member function not found in 'Graph'                                                                   | The first line of the body in Graph.cpp differs from the declaration in Graph.h – most often the const at the end is missing, or a parameter type differs.                                                  | Copy the line from the header, put Graph:: before the name and keep the const: bool Graph::hasEdge(int source, int destination) const.                      |
| error C2662: 'int Graph::outDegree(int)': cannot convert 'this' pointer from 'const Graph' to 'Graph &'                                                        | A const function (for example printDegrees) calls a function that is not declared const. A const function promises not to change the graph, so it may only call other const functions.                      | Add const to that function – in the header **and** in the .cpp.                                                                                             |
| fatal error C1083: Cannot open include file: 'Graph.h'                                                                                                         | Wrong relative path.                                                                                                                                                                                        | From Labs\Week09.cpp write "../Graph/Graph.h"; from main.cpp "Labs/Labs.h".                                                                                 |
| New folders appear inside CENG203_Lab\CENG203_Lab\\ next to Debug and x64.                                                                                     | You right-clicked the build folder in Folder View.                                                                                                                                                          | Move them with File Explorer next to CENG203_Lab.vcxproj and main.cpp, then Include In Project.                                                             |
| error C2065: 'queue': undeclared identifier or error C2039: 'list': is not a member of 'std'                                                                   | A library header is missing: \<queue\> for std::queue (Q6), \<list\> and \<vector\> for the adjacency lists. A **header** has no using namespace std;, so the types must be written std::list\<int\> there. | Add the \#include at the top of the file that uses the name; write std:: inside headers.                                                                    |
| Unhandled exception at 0x…: Stack overflow (code 0xC00000FD) inside cycleFromDirected or cycleFromUndirected                                                   | The depth-first search never marks a vertex as visited – or marks it only after the recursive calls. On a cycle it walks around for ever, one stack frame per step (Week 5).                                | The first statement of the DFS function is visited\[v\] = true;. Stop the program with Shift+F5.                                                            |
| A dialog Debug Assertion Failed! … Expression: vector subscript out of range                                                                                   | A vertex number outside 0 … n-1: addEdge(1, 5) in a graph with 3 vertices and no range check, or m\[u\]\[v\] on a matrix that was not created with n rows of n columns.                                     | Check both vertex numbers before you touch adjList. Press **Retry** and open Debug → Windows → Call Stack: the first line with your file name is the place. |
| The undirected graph shows every edge **twice**, and out+in is twice the number of neighbours.                                                                 | Not a mistake: an undirected edge u–v is stored in **both** lists – v in u’s list and u in v’s list.                                                                                                        | Expected (Q1, Q2). edgeCount() still counts it once.                                                                                                        |
| LNK1168: cannot open …\CENG203_Lab.exe for writing – or the program behaves like an old version                                                                | The previous run is still open, so the .exe cannot be replaced; or the build failed and the old .exe was started.                                                                                           | Close the console window, then Build → **Rebuild Solution** and read the Output window before you run.                                                      |

**A.2 Project File Check – the File Is on Disk but Not in the Build**

Visual Studio compiles only the files listed in CENG203_Lab.vcxproj. That file is plain XML; Include In Project does nothing more than add one line to it. If a line is missing – because the project was not saved, because you created the file in Folder View, or because a Git merge lost it – the file sits in Solution Explorer or on disk, but it is never compiled and the linker reports LNK2019 for everything inside it.

**Check:** the Output window after a build lists every .cpp that was compiled (Graph.cpp, Week09.cpp, …). A .cpp that never appears there is not in the project. Or search the file: in PowerShell, inside the project folder:

> cd C:\CENG203\CENG203_Lab
>
> Select-String -Path CENG203_Lab.vcxproj -Pattern 'ClCompile Include\|ClInclude Include'

**Repair by hand** (a few lines of XML):

> **Step 1** Close the solution (File → Close Solution) or right-click the project → **Unload Project**.
>
> **Step 2** Open CENG203_Lab.vcxproj with Notepad (right-click → Open with → Notepad). Do not rename it.
>
> **Step 3** Find the block that contains \<ClCompile Include="main.cpp" /\>. Every .cpp of the project needs one such line; every .h needs a \<ClInclude …/\> line in the next block. Paths are relative to the folder of the .vcxproj and use backslashes. The complete Week 9 list:
>
> \<ItemGroup\>
>
> \<ClCompile Include="main.cpp" /\>
>
> \<ClCompile Include="Labs\Week02.cpp" /\>
>
> \<ClCompile Include="Labs\Week03.cpp" /\>
>
> \<ClCompile Include="Labs\Week04.cpp" /\>
>
> \<ClCompile Include="Labs\Week05.cpp" /\>
>
> \<ClCompile Include="Labs\Week06.cpp" /\>
>
> \<ClCompile Include="Labs\Week07.cpp" /\>
>
> \<ClCompile Include="Labs\Week08.cpp" /\>
>
> \<ClCompile Include="Labs\Week09.cpp" /\>
>
> \<ClCompile Include="LinkedList\LinkedList.cpp" /\>
>
> \<ClCompile Include="LinkedList\CircularList.cpp" /\>
>
> \<ClCompile Include="LinkedList\DoublyLinkedList.cpp" /\>
>
> \<ClCompile Include="Stack\Stack.cpp" /\>
>
> \<ClCompile Include="Stack\ArrayStack.cpp" /\>
>
> \<ClCompile Include="Queue\Queue.cpp" /\>
>
> \<ClCompile Include="Queue\CircularQueue.cpp" /\>
>
> \<ClCompile Include="Recursion\Recursion.cpp" /\>
>
> \<ClCompile Include="Tree\TreeUtils.cpp" /\>
>
> \<ClCompile Include="Tree\BST.cpp" /\>
>
> \<ClCompile Include="Tree\ExpressionTree.cpp" /\>
>
> \<ClCompile Include="Heap\MaxHeap.cpp" /\>
>
> \<ClCompile Include="Heap\PriorityQueue.cpp" /\>
>
> \<ClCompile Include="Hash\HashFunctions.cpp" /\>
>
> \<ClCompile Include="Hash\HashTableChaining.cpp" /\>
>
> \<ClCompile Include="Hash\HashTableOpen.cpp" /\>
>
> \<ClCompile Include="Graph\Graph.cpp" /\>
>
> \</ItemGroup\>
>
> \<ItemGroup\>
>
> \<ClInclude Include="Labs\Labs.h" /\>
>
> \<ClInclude Include="LinkedList\Node.h" /\>
>
> \<ClInclude Include="LinkedList\LinkedList.h" /\>
>
> \<ClInclude Include="LinkedList\CircularList.h" /\>
>
> \<ClInclude Include="LinkedList\DNode.h" /\>
>
> \<ClInclude Include="LinkedList\DoublyLinkedList.h" /\>
>
> \<ClInclude Include="Stack\Stack.h" /\>
>
> \<ClInclude Include="Stack\ArrayStack.h" /\>
>
> \<ClInclude Include="Queue\Queue.h" /\>
>
> \<ClInclude Include="Queue\CircularQueue.h" /\>
>
> \<ClInclude Include="Recursion\Recursion.h" /\>
>
> \<ClInclude Include="Tree\TreeNode.h" /\>
>
> \<ClInclude Include="Tree\TreeUtils.h" /\>
>
> \<ClInclude Include="Tree\BST.h" /\>
>
> \<ClInclude Include="Tree\ExpressionTree.h" /\>
>
> \<ClInclude Include="Heap\MaxHeap.h" /\>
>
> \<ClInclude Include="Heap\PriorityQueue.h" /\>
>
> \<ClInclude Include="Hash\HashFunctions.h" /\>
>
> \<ClInclude Include="Hash\HashTableChaining.h" /\>
>
> \<ClInclude Include="Hash\HashTableOpen.h" /\>
>
> \<ClInclude Include="Graph\Graph.h" /\>
>
> \</ItemGroup\>
>
> **Step 4** Add the missing lines (or replace both blocks with the list above – only files that really exist on disk). Keep the XML exact: \<ClCompile Include="…" /\> with the closing /\>. Save.
>
> **Step 5** Reopen CENG203_Lab.sln (or Reload Project) and build. If Visual Studio says The project file could not be loaded, a bracket or quote is missing – fix the line or undo the edit.
>
> **Note:** CENG203_Lab.vcxproj.filters only controls the folders shown in Solution Explorer (filters are virtual folders). A file that is in .filters but not in .vcxproj is not compiled; a file in .vcxproj but not in .filters is compiled and simply appears at the top level. If the .filters file is damaged, delete it – Visual Studio recreates it on the next save.
>
> **Tip:** Prevention: after Include In Project always press File → **Save All** (Ctrl+Shift+S). The project file must change on disk – check its modified time in File Explorer.

**A.3 Files This Week**

> C:\CENG203\CENG203_Lab\\
>
> │ main.cpp ← ADD menu line 9 + case 9: runWeek09();
>
> ├── Labs\\
>
> │ Labs.h ← ADD void runWeek09();
>
> │ Week09.cpp ← NEW test code (given in A.4)
>
> ├── LinkedList\\ ... Hash\\ ← unchanged
>
> └── Graph\\ ← NEW folder
>
> Graph.h ← given: the class
>
> Graph.cpp ← given + stubs: Q1 - Q7
>
> **Step 1** In Labs.h add void runWeek09();. In main.cpp add cout \<\< " 9. Week 9 - Graphs" \<\< endl; and case 9: runWeek09(); break;.
>
> **Step 2** Solution view, Show All Files on: right-click the project → Add → **New Folder** → Graph. Add Graph.h (Header File) and Graph.cpp (C++ File) to it and type them from A.4. Graph.cpp must appear in the Output window when you build – if not, A.2.
>
> **Step 3** Add Labs\Week09.cpp and type the test code of A.4.
>
> **Step 4** Build (Ctrl+Shift+B) → 1 succeeded → run (Ctrl+F5) → 9. Every \[Qn\] line prints – 0 edges, empty lists, a matrix of zeros, false everywhere: correct for now, the bodies are stubs. Commit (Week 9 - setup).
>
> **Note:** The solution code of the programming questions is published after the lab in the course repository: https://github.com/rushout912/CENG203_Lab. Written answers are discussed in class – write your own first.

**A.4 Code to Type**

The header is complete – type it exactly, it is the contract between the files. Graph.cpp contains the parts that are given plus a stub (// TODO) for every function you write in Part B. Week09.cpp is the test code: it prints one \[Qn\] block per question.

> ***Graph\Graph.h (given)***
>
> \#pragma once
>
> \#include \<vector\>
>
> \#include \<list\>
>
> // Week 9: a graph stored as ADJACENCY LISTS. The vertices are numbered
>
> // 0 ... n-1, and adjList\[v\] lists every vertex that v has an edge TO.
>
> class Graph
>
> {
>
> private:
>
> int numVertices;
>
> int numEdges;
>
> bool directed; // false = undirected
>
> std::vector\<std::list\<int\>\> adjList; // adjList\[v\]: v's neighbours
>
> bool cycleFromDirected(int v, std::vector\<bool\>& visited,
>
> std::vector\<bool\>& onStack) const; // Q4
>
> bool cycleFromUndirected(int v, int parent,
>
> std::vector\<bool\>& visited) const; // Q5
>
> public:
>
> Graph(int vertices, bool isDirected = true);
>
> bool addEdge(int source, int destination); // Q1: false = no such
>
> // vertex, loop, double
>
> int outDegree(int v) const; // Q2
>
> int inDegree(int v) const; // Q2
>
> std::vector\<std::vector\<int\>\> toMatrix() const; // Q3
>
> bool hasEdge(int source, int destination) const; // Q3
>
> bool hasCycle() const; // Q4: directed graphs
>
> bool isDAG() const; // Q4
>
> bool hasCycleUndirected() const; // Q5
>
> bool topologicalSort(std::vector\<int\>& order) const; // Q6
>
> bool removeEdge(int source, int destination); // Q7
>
> int vertexCount() const;
>
> int edgeCount() const;
>
> bool isDirected() const;
>
> void display() const; // one line per vertex
>
> void printDegrees() const; // the degree table
>
> void printMatrix() const; // uses toMatrix()
>
> };
>
> ***Graph\Graph.cpp (given: the constructor and everything below the “given” line; Q1–Q7 are stubs)***
>
> \#include "Graph.h"
>
> \#include \<iostream\>
>
> \#include \<iomanip\>
>
> \#include \<queue\> // std::queue for Kahn's method (Q6)
>
> using namespace std;
>
> Graph::Graph(int vertices, bool isDirected)
>
> {
>
> numVertices = vertices;
>
> numEdges = 0;
>
> directed = isDirected;
>
> adjList.resize(vertices); // one empty list per vertex
>
> }
>
> // ============================ Q1 ============================
>
> bool Graph::addEdge(int source, int destination)
>
> {
>
> return false; // TODO: check, push_back, count
>
> }
>
> // ============================ Q2 ============================
>
> int Graph::outDegree(int v) const
>
> {
>
> return 0; // TODO: the length of v's list
>
> }
>
> int Graph::inDegree(int v) const
>
> {
>
> return 0; // TODO: count v in ALL the lists
>
> }
>
> // ============================ Q3 ============================
>
> vector\<vector\<int\>\> Graph::toMatrix() const
>
> {
>
> vector\<vector\<int\>\> m(numVertices, vector\<int\>(numVertices, 0));
>
> // TODO: m\[u\]\[v\] = 1 for every edge u -\> v
>
> return m;
>
> }
>
> bool Graph::hasEdge(int source, int destination) const
>
> {
>
> return false; // TODO: walk source's list
>
> }
>
> // ============================ Q4 ============================
>
> bool Graph::cycleFromDirected(int v, vector\<bool\>& visited,
>
> vector\<bool\>& onStack) const
>
> {
>
> return false; // TODO: DFS with an onStack mark
>
> }
>
> bool Graph::hasCycle() const
>
> {
>
> return false; // TODO: start a DFS from every
>
> } // vertex not visited yet
>
> bool Graph::isDAG() const
>
> {
>
> return false; // TODO
>
> }
>
> // ============================ Q5 ============================
>
> bool Graph::cycleFromUndirected(int v, int parent,
>
> vector\<bool\>& visited) const
>
> {
>
> return false; // TODO: DFS that skips the parent
>
> }
>
> bool Graph::hasCycleUndirected() const
>
> {
>
> return false; // TODO
>
> }
>
> // ============================ Q6 ============================
>
> bool Graph::topologicalSort(vector\<int\>& order) const
>
> {
>
> order.clear();
>
> return false; // TODO: Kahn's method with a queue
>
> }
>
> // ============================ Q7 ============================
>
> bool Graph::removeEdge(int source, int destination)
>
> {
>
> return false; // TODO: list::remove, count
>
> }
>
> // ============================ given ============================
>
> int Graph::vertexCount() const
>
> {
>
> return numVertices;
>
> }
>
> int Graph::edgeCount() const
>
> {
>
> return numEdges;
>
> }
>
> bool Graph::isDirected() const
>
> {
>
> return directed;
>
> }
>
> void Graph::display() const
>
> {
>
> for (int v = 0; v \< numVertices; v++) {
>
> cout \<\< setw(4) \<\< v \<\< ":";
>
> for (int w : adjList\[v\])
>
> cout \<\< " " \<\< w;
>
> cout \<\< endl;
>
> }
>
> }
>
> void Graph::printDegrees() const
>
> {
>
> cout \<\< " vertex out in out+in" \<\< endl;
>
> for (int v = 0; v \< numVertices; v++) {
>
> int out = outDegree(v);
>
> int in = inDegree(v);
>
> cout \<\< setw(8) \<\< v \<\< setw(5) \<\< out \<\< setw(4) \<\< in
>
> \<\< setw(8) \<\< out + in \<\< endl;
>
> }
>
> }
>
> void Graph::printMatrix() const
>
> {
>
> vector\<vector\<int\>\> m = toMatrix();
>
> cout \<\< " ";
>
> for (int v = 0; v \< numVertices; v++)
>
> cout \<\< setw(3) \<\< v;
>
> cout \<\< endl;
>
> for (int u = 0; u \< numVertices; u++) {
>
> cout \<\< setw(4) \<\< u \<\< ":";
>
> for (int v = 0; v \< numVertices; v++) {
>
> bool inside = u \< (int)m.size() && v \< (int)m\[u\].size();
>
> cout \<\< setw(3) \<\< (inside ? m\[u\]\[v\] : 0); // safe size
>
> }
>
> cout \<\< endl;
>
> }
>
> }
>
> ***Labs\Week09.cpp (given: the test code – type it completely)***
>
> \#include "Labs.h"
>
> \#include "../Graph/Graph.h"
>
> \#include \<iostream\>
>
> \#include \<string\>
>
> \#include \<vector\>
>
> using namespace std;
>
> // Builds a graph from an edge list: { 0,1, 0,2 } = edges 0-1 and 0-2
>
> Graph w9Graph(int vertices, bool isDirected, const vector\<int\>& edges)
>
> {
>
> Graph g(vertices, isDirected);
>
> for (int i = 0; i + 1 \< (int)edges.size(); i += 2)
>
> g.addEdge(edges\[i\], edges\[i + 1\]);
>
> return g;
>
> }
>
> // Prints a list of vertices, e.g. a topological order
>
> void w9Print(const vector\<int\>& vertices)
>
> {
>
> for (int v : vertices)
>
> cout \<\< " " \<\< v;
>
> }
>
> // Q4, Q5: one line with both cycle tests of a graph
>
> void w9Cycles(const char\* tag, const char\* name, const Graph& g)
>
> {
>
> bool directedTest = g.hasCycle();
>
> bool undirectedTest = g.hasCycleUndirected();
>
> cout \<\< tag \<\< " " \<\< name \<\< ": hasCycle = " \<\< directedTest
>
> \<\< " hasCycleUndirected = " \<\< undirectedTest \<\< endl;
>
> }
>
> void runWeek09()
>
> {
>
> cout \<\< "--- Week 9: Graphs and Graph Representations ---" \<\< endl;
>
> cout \<\< boolalpha;
>
> // ---------- Q1: building a graph ----------
>
> Graph dir = w9Graph(3, true, { 0,1, 0,2, 1,2 });
>
> Graph und = w9Graph(3, false, { 0,1, 0,2, 1,2 });
>
> cout \<\< "\[Q1\] directed, " \<\< dir.edgeCount() \<\< " edges:" \<\< endl;
>
> dir.display();
>
> cout \<\< "\[Q1\] undirected, " \<\< und.edgeCount() \<\< " edges:" \<\< endl;
>
> und.display();
>
> bool a = und.addEdge(1, 5);
>
> bool b = und.addEdge(2, 2);
>
> bool c = und.addEdge(1, 0);
>
> cout \<\< "\[Q1\] addEdge(1, 5) = " \<\< a \<\< " addEdge(2, 2) = " \<\< b
>
> \<\< " addEdge(1, 0) = " \<\< c \<\< endl;
>
> // ---------- Q2: degrees ----------
>
> Graph d4 = w9Graph(4, true, { 0,1, 0,2, 1,3, 2,3, 3,0 });
>
> Graph u4 = w9Graph(4, false, { 0,1, 0,2, 1,3, 2,3 });
>
> cout \<\< "\[Q2\] directed, " \<\< d4.edgeCount() \<\< " edges:" \<\< endl;
>
> d4.display();
>
> d4.printDegrees();
>
> cout \<\< "\[Q2\] undirected, " \<\< u4.edgeCount() \<\< " edges:" \<\< endl;
>
> u4.display();
>
> u4.printDegrees();
>
> // ---------- Q3: adjacency matrix ----------
>
> cout \<\< "\[Q3\] matrix of the directed graph of Q2:" \<\< endl;
>
> d4.printMatrix();
>
> cout \<\< "\[Q3\] matrix of the undirected graph of Q2:" \<\< endl;
>
> u4.printMatrix();
>
> bool e1 = d4.hasEdge(3, 0);
>
> bool e2 = d4.hasEdge(0, 3);
>
> bool e3 = u4.hasEdge(3, 1);
>
> cout \<\< "\[Q3\] directed: hasEdge(3, 0) = " \<\< e1
>
> \<\< " hasEdge(0, 3) = " \<\< e2 \<\< endl;
>
> cout \<\< "\[Q3\] undirected: hasEdge(3, 1) = " \<\< e3 \<\< endl;
>
> // ---------- Q4: cycles in directed graphs ----------
>
> Graph ring = w9Graph(4, true, { 0,1, 1,2, 2,3, 3,0 });
>
> Graph dag = w9Graph(5, true, { 0,1, 0,2, 1,3, 2,4, 3,4 });
>
> bool r1 = ring.hasCycle();
>
> bool r2 = ring.isDAG();
>
> cout \<\< "\[Q4\] ring 0-\>1-\>2-\>3-\>0: hasCycle = " \<\< r1 \<\< " isDAG = "
>
> \<\< r2 \<\< endl;
>
> r1 = dag.hasCycle();
>
> r2 = dag.isDAG();
>
> cout \<\< "\[Q4\] 5-vertex graph: hasCycle = " \<\< r1 \<\< " isDAG = "
>
> \<\< r2 \<\< endl;
>
> dag.display();
>
> r1 = d4.hasCycle();
>
> cout \<\< "\[Q4\] directed graph of Q2: hasCycle = " \<\< r1 \<\< endl;
>
> // ---------- Q5: cycles in undirected graphs ----------
>
> Graph triangle = w9Graph(3, false, { 0,1, 1,2, 2,0 });
>
> Graph path = w9Graph(3, false, { 0,1, 1,2 });
>
> Graph twoParts = w9Graph(5, false, { 0,1, 2,3, 3,4, 4,2 });
>
> w9Cycles("\[Q5\]", "triangle 0-1-2-0 ", triangle);
>
> w9Cycles("\[Q5\]", "path 0-1-2 ", path);
>
> w9Cycles("\[Q5\]", "0-1 and 2-3-4-2 ", twoParts);
>
> // ---------- Q6: topological sort ----------
>
> const string courses\[\] = { "Math 101", "Programming I",
>
> "Data Structures", "Algorithms", "Database Systems",
>
> "AI Fundamentals" };
>
> Graph plan = w9Graph(6, true,
>
> { 0,1, 1,2, 2,3, 1,4, 3,5, 4,5 });
>
> vector\<int\> order;
>
> bool ok = plan.topologicalSort(order);
>
> cout \<\< "\[Q6\] courses: sorted = " \<\< ok \<\< ", order:";
>
> w9Print(order);
>
> cout \<\< endl;
>
> for (int i = 0; i \< (int)order.size(); i++) {
>
> int v = order\[i\];
>
> string name = (v \>= 0 && v \< 6) ? courses\[v\] : "??";
>
> cout \<\< "\[Q6\] " \<\< i + 1 \<\< ". " \<\< name \<\< endl;
>
> }
>
> ok = dag.topologicalSort(order);
>
> cout \<\< "\[Q6\] 5-vertex graph of Q4: sorted = " \<\< ok \<\< ", order:";
>
> w9Print(order);
>
> cout \<\< endl;
>
> ok = und.topologicalSort(order);
>
> cout \<\< "\[Q6\] undirected graph of Q1: sorted = " \<\< ok \<\< endl;
>
> // ---------- Q7: invalid dependency structures ----------
>
> ok = ring.topologicalSort(order);
>
> cout \<\< "\[Q7\] ring of Q4: sorted = " \<\< ok \<\< ", order:";
>
> w9Print(order);
>
> cout \<\< endl;
>
> Graph bad = w9Graph(6, true, { 0,1, 1,2, 2,3, 3,1, 3,4, 0,5 });
>
> ok = bad.topologicalSort(order);
>
> cout \<\< "\[Q7\] 6 courses: sorted = " \<\< ok \<\< ", order:";
>
> w9Print(order);
>
> cout \<\< endl;
>
> bool removed = bad.removeEdge(3, 1);
>
> bool again = bad.removeEdge(3, 1);
>
> cout \<\< "\[Q7\] removeEdge(3, 1) = " \<\< removed \<\< " again = " \<\< again
>
> \<\< endl;
>
> ok = bad.topologicalSort(order);
>
> cout \<\< "\[Q7\] 6 courses: sorted = " \<\< ok \<\< ", order:";
>
> w9Print(order);
>
> cout \<\< endl;
>
> removed = und.removeEdge(2, 0);
>
> cout \<\< "\[Q7\] undirected graph of Q1: removeEdge(2, 0) = " \<\< removed
>
> \<\< ", " \<\< und.edgeCount() \<\< " edges left:" \<\< endl;
>
> und.display();
>
> }
>
> ***Labs\Labs.h and main.cpp – the lines to add***
>
> // Labs.h: one more prototype at the end
>
> void runWeek09();
>
> // main.cpp: inside the menu, after the Week 8 line ...
>
> cout \<\< " 9. Week 9 - Graphs" \<\< endl;
>
> // ... and inside the switch, after case 8
>
> case 9: runWeek09(); break;

**A.5 Recap – Graphs on One Page**

A graph G = (V, E) is a set of **vertices** V and a set of **edges** E. In this lab the vertices are numbered 0 … n-1. In an **undirected** graph an edge {u, v} connects both ways; in a **directed** graph an edge (u, v), written u → v, goes one way only. As in the lecture, a vertex is never adjacent to itself (no loops), and there is at most one edge from u to v. The two graphs of Q2 and Q3:

> directed: 0-\>1 0-\>2 1-\>3 2-\>3 3-\>0 undirected: 0-1 0-2 1-3 2-3
>
> 0 ------\> 1 0 ------- 1
>
> \| ^ \| \| \|
>
> \| \\ \| \| \|
>
> v \\ v \| \|
>
> 2 ------\> 3 2 ------- 3

| **Term**               | **Meaning**                                                            | **In the directed graph above**         |
|------------------------|------------------------------------------------------------------------|-----------------------------------------|
| adjacent / neighbour   | v is a neighbour of u if there is an edge from u to v                  | the neighbours of 0 are 1 and 2         |
| degree (undirected)    | the number of neighbours                                               | every vertex of the undirected graph: 2 |
| out-degree / in-degree | edges leaving / entering a vertex (directed graphs)                    | vertex 3: out 1, in 2                   |
| source / sink          | a vertex with in-degree 0 / with out-degree 0                          | none here – every vertex has both       |
| path                   | a sequence of vertices, each joined to the next by an edge             | 0 → 1 → 3                               |
| cycle                  | a path of at least one edge that returns to its first vertex           | 0 → 1 → 3 → 0                           |
| DAG                    | a **d**irected **a**cyclic **g**raph – a directed graph without cycles | not a DAG: it has a cycle               |
| tree / forest          | a connected undirected graph without cycles / a set of trees           | Week 6: a tree has \|V\| − 1 edges      |

**Two ways to store a graph** (n vertices, m edges):

|                           | **Adjacency matrix**                                      | **Adjacency lists**                       |
|---------------------------|-----------------------------------------------------------|-------------------------------------------|
| what it is                | an n × n table: m\[u\]\[v\] = 1 if there is an edge u → v | for every vertex a list of its neighbours |
| memory                    | O(n²)                                                     | O(n + m)                                  |
| “is there an edge u → v?” | O(1)                                                      | O(out-degree of u)                        |
| visit every edge once     | O(n²)                                                     | O(n + m)                                  |
| better for                | dense graphs (many edges)                                 | sparse graphs (few edges)                 |

> **Tip:** This week’s algorithms are built from things you already know: a **depth-first search** is the recursion of Week 5 walking along the adjacency lists, and **Kahn’s topological sort** keeps the vertices that are ready in a FIFO queue – std::queue, the library version of Week 4’s Queue, as in the level order of Week 6 (push, front, pop, empty).

**Checkpoint before Part B:**

> ☐ Graph\\ folder with two files, Week09.cpp, menu option 9 – build succeeds; every \[Qn\] line prints (0 edges, zeros, false).
>
> ☐ Committed Week 9 - setup.

# **PART B – QUESTIONS**

Questions are ordered from easy to hard. Implement each function in Graph\Graph.cpp, build, run menu option 9 and compare with the expected output. Write the answers to the lettered sub-questions in the boxes. The solution code is published after the lab at https://github.com/rushout912/CENG203_Lab – the written answers are yours.

1.  **Building a Graph (easy) *(10 pts)***

> Implement addEdge(source, destination). Return false – and change nothing – if one of the two vertex numbers is outside 0 … numVertices-1, if source == destination (no loops), or if destination is already in the list of source. Otherwise append destination to adjList\[source\]; in an **undirected** graph also append source to adjList\[destination\]; count the edge (numEdges++) and return true. Week09.cpp adds the edges 0–1, 0–2 and 1–2 to a directed and to an undirected graph.
>
> ***Expected output***
>
> \[Q1\] directed, 3 edges:
>
> 0: 1 2
>
> 1: 2
>
> 2:
>
> \[Q1\] undirected, 3 edges:
>
> 0: 1 2
>
> 1: 0 2
>
> 2: 0 1
>
> \[Q1\] addEdge(1, 5) = false addEdge(2, 2) = false addEdge(1, 0) = false
>
> **a)** Draw both graphs (circles for vertices, arrows or lines for edges). Both graphs have 3 edges – how many list entries does each of them store, and why?
>
> **b)** Explain each of the three false results. Which one would crash the program without the check, and why does addEdge(1, 0) find the edge 0–1 although the call names the vertices the other way round?
>
> **c)** How many edges can an undirected graph with n vertices have at most, and a directed one? Compare with the two graphs above (n = 3).

2.  **Degrees (easy) *(10 pts)***

> Implement outDegree(v) – the length of v’s own list – and inDegree(v) – how often v appears in **all** the lists. printDegrees (given) prints both for every vertex, and their sum. Week09.cpp builds the two graphs drawn in A.5.
>
> ***Expected output***
>
> \[Q2\] directed, 5 edges:
>
> 0: 1 2
>
> 1: 3
>
> 2: 3
>
> 3: 0
>
> vertex out in out+in
>
> 0 2 1 3
>
> 1 1 1 2
>
> 2 1 1 2
>
> 3 1 2 3
>
> \[Q2\] undirected, 4 edges:
>
> 0: 1 2
>
> 1: 0 3
>
> 2: 0 3
>
> 3: 1 2
>
> vertex out in out+in
>
> 0 2 2 4
>
> 1 2 2 4
>
> 2 2 2 4
>
> 3 2 2 4
>
> **a)** Add up the out column and the in column of the directed graph. Why are both sums equal to the number of edges – for every directed graph?
>
> **b)** In the undirected graph every vertex has 2 neighbours, yet out+in says 4. Which column is the degree? What do the degrees of an undirected graph always add up to, and why?
>
> **c)** outDegree costs O(1), inDegree walks every list: O(n + m). What does printDegrees cost for n vertices? How could you compute **all** in-degrees together in O(n + m)?

3.  **Adjacency Matrix versus Adjacency Lists (easy–medium) *(15 pts)***

> Implement toMatrix() – the n × n matrix of zeros is given; set m\[u\]\[v\] = 1 for every edge u → v by walking all the lists – and hasEdge(source, destination), which answers from the lists: walk the list of source (return false for a source outside 0 … n-1). printMatrix (given) prints the matrix.
>
> ***Expected output***
>
> \[Q3\] matrix of the directed graph of Q2:
>
> 0 1 2 3
>
> 0: 0 1 1 0
>
> 1: 0 0 0 1
>
> 2: 0 0 0 1
>
> 3: 1 0 0 0
>
> \[Q3\] matrix of the undirected graph of Q2:
>
> 0 1 2 3
>
> 0: 0 1 1 0
>
> 1: 1 0 0 1
>
> 2: 1 0 0 1
>
> 3: 0 1 1 0
>
> \[Q3\] directed: hasEdge(3, 0) = true hasEdge(0, 3) = false
>
> \[Q3\] undirected: hasEdge(3, 1) = true
>
> **a)** In the directed matrix: what do a row sum and a column sum tell you? Check against the degree table of Q2. Why is hasEdge(3, 0) true but hasEdge(0, 3) false?
>
> **b)** Why is the matrix of the undirected graph symmetric (m\[u\]\[v\] == m\[v\]\[u\])? How many 1s does it contain, and how many does the directed matrix contain?
>
> **c)** Fill in the costs for a graph with n vertices and m edges.

| **Task**                  | **Adjacency matrix** | **Adjacency lists** |
|---------------------------|----------------------|---------------------|
| memory                    |                      |                     |
| “is there an edge u → v?” |                      |                     |
| list all neighbours of u  |                      |                     |
| in-degree of v            |                      |                     |

> **d)** A road map of Turkey has about 1 000 000 crossings (vertices), and each crossing has about 3 roads. Estimate the size of both representations. Which one would you choose for it, and for which kind of graph is the matrix the better choice?

4.  **Cycles in a Directed Graph (medium) *(15 pts)***

> A **depth-first search** (DFS) follows one path as deep as it can before it backs up – the recursion of Week 5 walking along the lists. To find a cycle the DFS keeps two marks per vertex: visited (ever entered) and onStack (on the path from the start vertex to the current vertex – exactly the vertices whose calls are still running). An edge to a vertex that is **on the stack** closes a cycle. Implement:

- cycleFromDirected(v, visited, onStack): set both marks of v; for every neighbour w: if onStack\[w\], return true; if w is not visited and cycleFromDirected(w, …) returns true, return true. After the loop clear onStack\[v\] – v is finished – and return false;

- hasCycle(): two vectors of n times false; start cycleFromDirected from **every** vertex that is not visited yet;

- isDAG(): true for a directed graph without a cycle.

> ***Expected output***
>
> \[Q4\] ring 0-\>1-\>2-\>3-\>0: hasCycle = true isDAG = false
>
> \[Q4\] 5-vertex graph: hasCycle = false isDAG = true
>
> 0: 1 2
>
> 1: 3
>
> 2: 4
>
> 3: 4
>
> 4:
>
> \[Q4\] directed graph of Q2: hasCycle = true
>
> **a)** Trace the DFS of hasCycle() on the 5-vertex graph. Write each step (enter v / edge v → w / leave v) and the vertices on the stack after it.

| **Step** | **What happens** | **onStack after the step** |
|----------|------------------|----------------------------|
| 1        |                  |                            |
| 2        |                  |                            |
| 3        |                  |                            |
| 4        |                  |                            |
| 5        |                  |                            |
| 6        |                  |                            |
| 7        |                  |                            |
| 8        |                  |                            |
| 9        |                  |                            |

> **b)** Step 8 meets vertex 4 a second time. Why would a test with visited alone report a cycle that does not exist? Why is an edge to a vertex **on the stack** a real cycle?
>
> **c)** Which cycle does the DFS find in the directed graph of Q2 – which edge closes it? Why does hasCycle() start a DFS from **every** unvisited vertex, not only from vertex 0? Give a small directed graph in which a DFS from vertex 0 alone misses a cycle.

5.  **Cycles in an Undirected Graph (medium–hard) *(15 pts)***

> Week09.cpp runs the directed hasCycle() of Q4 on three undirected graphs – and the result for the path 0–1–2 is wrong. Implement the undirected version: cycleFromUndirected(v, parent, visited) marks v and looks at every neighbour w: skip w if it is the parent (the vertex the DFS came from); if w is already visited, a second way to w exists – return true; otherwise recurse with v as the new parent. hasCycleUndirected() starts it with parent −1 from every unvisited vertex.
>
> ***Expected output***
>
> \[Q5\] triangle 0-1-2-0 : hasCycle = true hasCycleUndirected = true
>
> \[Q5\] path 0-1-2 : hasCycle = true hasCycleUndirected = false
>
> \[Q5\] 0-1 and 2-3-4-2 : hasCycle = true hasCycleUndirected = true
>
> **a)** The path 0–1–2 has no cycle, but hasCycle() says true. Follow its DFS: at which edge does it stop, and why does **every** undirected edge look like a cycle to the directed algorithm?
>
> **b)** Trace hasCycleUndirected() on the triangle: write the calls with their parent, and the edge that reports the cycle.
>
> **c)** The third graph has two parts: 0–1 and the triangle 2–3–4. What would the answer be if hasCycleUndirected() started only one DFS, from vertex 0?
>
> **d)** An undirected graph without cycles is a **forest**, and a forest with \|V\| vertices and \|E\| edges consists of exactly \|V\| − \|E\| trees. Use this rule to prove – without running anything – that the third graph must contain a cycle. How many edges can a connected undirected graph with n vertices have before it **must** contain a cycle?

6.  **Topological Sort: Course Prerequisites (hard) *(15 pts)***

> A **topological order** of a directed graph lists every vertex once, and for every edge u → v it lists u before v. Prerequisites are the classic example: the edge 1 → 2 says “take Programming I before Data Structures”. Implement **Kahn’s method** in topologicalSort(order): return false with an empty order for an undirected graph. Otherwise compute every in-degree in one pass over all lists; push every vertex with in-degree 0 into a std::queue\<int\> – it has no open prerequisite. While the queue is not empty: take the front vertex u, append it to order, and lower the in-degree of each neighbour of u by one – a neighbour that reaches 0 goes into the queue. Return true if order contains all n vertices.
>
> +--\> 2 --\> 3 --+ 0 Math 101 3 Algorithms
>
> 0 --\> 1 --+ +--\> 5 1 Programming I 4 Database Systems
>
> +--\> 4 --------+ 2 Data Structures 5 AI Fundamentals
>
> ***Expected output***
>
> \[Q6\] courses: sorted = true, order: 0 1 2 4 3 5
>
> \[Q6\] 1. Math 101
>
> \[Q6\] 2. Programming I
>
> \[Q6\] 3. Data Structures
>
> \[Q6\] 4. Database Systems
>
> \[Q6\] 5. Algorithms
>
> \[Q6\] 6. AI Fundamentals
>
> \[Q6\] 5-vertex graph of Q4: sorted = true, order: 0 1 2 3 4
>
> \[Q6\] undirected graph of Q1: sorted = false
>
> **a)** Trace Kahn’s method on the course graph.

| **Step** | **Taken from the queue** | **In-degrees lowered (vertex: new value)** | **Queue after the step** |
|----------|--------------------------|--------------------------------------------|--------------------------|
| start    | –                        |                                            |                          |
| 1        |                          |                                            |                          |
| 2        |                          |                                            |                          |
| 3        |                          |                                            |                          |
| 4        |                          |                                            |                          |
| 5        |                          |                                            |                          |
| 6        |                          |                                            |                          |

> **b)** The program printed one order. List **all** valid orders of the six courses. What would come out if the queue were replaced by a std::stack\<int\>?
>
> **c)** Check the orders 0 2 1 3 4 and 0 1 3 4 2 for the 5-vertex graph of Q4 (its lists are printed in Q4). Which one is valid? Give a quick test that decides for any order whether it is topological.
>
> **d)** What does Kahn’s method cost for n vertices and m edges? Why must the graph be directed?

7.  **Invalid Dependency Structures (hard) *(20 pts)***

> A curriculum with a circular prerequisite cannot be completed – and Kahn’s method notices it on its own. Implement removeEdge(source, destination): return false if the edge does not exist (hasEdge); otherwise remove destination from the list of source (list::remove), in an undirected graph also source from the list of destination, do numEdges-- and return true. Week09.cpp sorts the ring of Q4, then a six-course plan with the circular prerequisite 1 → 2 → 3 → 1, removes the edge 3 → 1 and sorts again.
>
> 0 --\> 1 --\> 2 --\> 3 --\> 4
>
> \| ^ \|
>
> \| +-----------+ the edge 3 -\> 1 closes a cycle
>
> +---\> 5
>
> ***Expected output***
>
> \[Q7\] ring of Q4: sorted = false, order:
>
> \[Q7\] 6 courses: sorted = false, order: 0 5
>
> \[Q7\] removeEdge(3, 1) = true again = false
>
> \[Q7\] 6 courses: sorted = true, order: 0 1 5 2 3 4
>
> \[Q7\] undirected graph of Q1: removeEdge(2, 0) = true, 2 edges left:
>
> 0: 1
>
> 1: 0 2
>
> 2: 1
>
> **a)** Why is the order of the ring completely empty? Which property of a graph lets Kahn’s method start at all?
>
> **b)** The six-course plan stops after 0 5. Which courses are on the cycle, and which course is blocked although it is not on the cycle? What do all the missing vertices have in common?
>
> **c)** Many implementations call hasCycle() before Kahn’s method. Explain why order.size() \< n already proves that the graph has a cycle, and why a graph without a cycle is always sorted completely.
>
> **d)** Removing 3 → 1 made the plan valid. Which other single edges would also have done it? How do you decide which prerequisite is really wrong?
>
> **e)** removeEdge(2, 0) on the undirected graph names the edge “backwards”. Why does it still work, and what would go wrong if removeEdge removed only one direction?
>
> **f)** Commit and push (Week 9 - graphs). Write your repository URL here:

*– End of Worksheet –*
