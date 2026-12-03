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
<p><strong>CENG203 – Data Structures Lab Worksheet #8</strong></p></th>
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

| **Deney Tarihi /** *Lab Date:* **03.12.2026**  |       |       | **Deney Süresi /** *Lab* *Duration:* **120 minutes** |       |       |       |       |
|------------------------------------------------|-------|-------|------------------------------------------------------|-------|-------|-------|-------|
| **Soru Numarası /** *Numbers of the Questions* | **1** | **2** | **3**                                                | **4** | **5** | **6** | **7** |
| **Alınan Not /** *Scored Points*               |       |       |                                                      |       |       |       |       |

*\*The point for each question must be stated next to the question.*

# **PART A – GET READY (≈ 15 min)**

This week is about **hashing**. A hash function turns a key into a slot number, so a search jumps straight to the right place instead of walking a list (Week 3) or a tree (Week 6). Two keys that want the same slot **collide**, and this week you build the two classic answers: **separate chaining** – every slot keeps a linked list – and **open addressing** – the key looks for another free slot by linear probing, quadratic probing or double hashing. The rules do not change: one solution, one project, one main(), one folder per topic, one test function per week, commit and push at the end.

**A.1 Quick Notes – Mistakes We Keep Seeing**

Read this table before you ask for help.

| **What you see**                                                                                                                                                  | **Cause**                                                                                                                                                                                                                                    | **Fix**                                                                                                                                                                                   |
|-------------------------------------------------------------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Unable to start program '…\x64\Debug\CENG203_Lab.exe'. The system cannot find the file specified.                                                                 | There is no .exe: the last build failed, you never built, or you ran Clean. The dialog “There were build errors. Would you like to continue and run the last successful build?” means the same.                                              | Answer **No**. View → Error List, fix the **first** error, build (Ctrl+Shift+B) until the Output window says 1 succeeded, then run.                                                       |
| Toolbar shows Select Startup Item…; no Local Windows Debugger.                                                                                                    | Solution Explorer is in **Folder View**. No project is loaded.                                                                                                                                                                               | Solution Explorer toolbar → Switch Views (⇄) → CENG203_Lab.sln (.slnx in newer versions).                                                                                                 |
| error LNK2019: unresolved external symbol "int \_\_cdecl hashFunction(int,int)" … – or the same for runWeek08, HashTableOpen::insert, HashTableChaining::search … | Week08.cpp or one of the three .cpp files of Hash\\ is on disk but **not in the project**, so it is never compiled; or a body is missing / misspelled – for example bool insert(int key, int& probes) without HashTableOpen:: in front.      | Show All Files → right-click the greyed file or folder → **Include In Project** → File → **Save All** → build. The Output window must list every .cpp.                                    |
| Build succeeds but your new code never runs, or LNK2019 stays after Include In Project; Solution Explorer shows the file but the Output window never lists it.    | The file is missing from the \<ItemGroup\> of CENG203_Lab.vcxproj – the project was not saved, or the entry sits only in the .filters file.                                                                                                  | Section **A.2**: check and repair the project file by hand.                                                                                                                               |
| error LNK2005: main already defined in main.obj                                                                                                                   | A second file with its own main() is in the project – a small test program for the hash function, or an example from the internet. One project is **one** program and has **one** main().                                                    | Turn that main() into a normal function, call it from runWeek08(), and remove the extra file from the project.                                                                            |
| error LNK2005: "int \_\_cdecl hashFunction(int,int)" … already defined in HashFunctions.obj                                                                       | The body of hashFunction was typed into HashFunctions.h – four .cpp files include that header (the three of Hash\\ and Week08.cpp), so the body exists four times – or it was typed again in HashTableOpen.cpp.                              | One body, in HashFunctions.cpp. The other files only \#include "HashFunctions.h". (The two const int lines in HashTableOpen.h are fine: constants, not functions.)                        |
| fatal error C1083: Cannot open include file: 'HashTableOpen.h'                                                                                                    | Wrong relative path.                                                                                                                                                                                                                         | From Labs\Week08.cpp write "../Hash/HashTableOpen.h"; inside Hash\\ the files include each other as "HashFunctions.h" (same folder); from main.cpp "Labs/Labs.h".                         |
| New folders appear inside CENG203_Lab\CENG203_Lab\\ next to Debug and x64.                                                                                        | You right-clicked the build folder in Folder View.                                                                                                                                                                                           | Move them with File Explorer next to CENG203_Lab.vcxproj and main.cpp, then Include In Project.                                                                                           |
| error C2065: 'LINEAR': undeclared identifier                                                                                                                      | The enum Mode is declared **inside** the class HashTableOpen. Outside the class its names need the class name in front.                                                                                                                      | Write HashTableOpen::LINEAR (and ::QUADRATIC, ::DOUBLE_HASH) in Week08.cpp. Inside the member functions LINEAR alone works.                                                               |
| error C2039: 'list': is not a member of 'std', error C2065: 'list': undeclared identifier or error C3861: 'setw': identifier not found                            | A library header is missing: \<list\> for std::list, \<vector\> for std::vector, \<iomanip\> for setw. A **header** has no using namespace std;, so the type must be written std::list\<int\> there.                                         | Add the \#include at the top of the file that uses the name; write std:: inside headers.                                                                                                  |
| insert returns true, but search cannot find the key – or a key is stored twice.                                                                                   | insert, search and remove walk different probe sequences – for example one of them uses (h + 1) % size() instead of (h + i) % size(). A key is only found where insert put it.                                                               | All three functions must call probeIndex(key, i) with the same i = 0, 1, 2, … – never a formula of their own.                                                                             |
| A dialog Debug Assertion Failed! … Expression: vector subscript out of range                                                                                      | A slot number outside 0 … size()-1: a probe formula without % size() (h + i \* i), or a negative key – in C++ -23 % 11 is -1.                                                                                                                | Press **Retry** to stop in the debugger, then Debug → Windows → Call Stack: the first line with your file name is the place. Every probe formula ends in % size(); keys are \>= 0 (Q1 d). |
| The program hangs, or the same line is printed forever.                                                                                                           | A probe loop without a limit, such as while (table\[index\] != EMPTY_SLOT) index = (index + 1) % size(); – on a full table it never stops, and with quadratic probing or a bad step (Q4, Q5) it can circle forever even when slots are free. | Stop with Ctrl+C or Shift+F5. Probe at most size() times: for (int i = 0; i \< size(); i++), then return false.                                                                           |
| LNK1168: cannot open …\CENG203_Lab.exe for writing – or the program behaves like an old version                                                                   | The previous run is still open, so the .exe cannot be replaced; or the build failed and the old .exe was started.                                                                                                                            | Close the console window, then Build → **Rebuild Solution** and read the Output window before you run.                                                                                    |

**A.2 Project File Check – the File Is on Disk but Not in the Build**

Visual Studio compiles only the files listed in CENG203_Lab.vcxproj. That file is plain XML; Include In Project does nothing more than add one line to it. If a line is missing – because the project was not saved, because you created the file in Folder View, or because a Git merge lost it – the file sits in Solution Explorer or on disk, but it is never compiled and the linker reports LNK2019 for everything inside it.

**Check:** the Output window after a build lists every .cpp that was compiled (HashFunctions.cpp, HashTableChaining.cpp, HashTableOpen.cpp, Week08.cpp, …). A .cpp that never appears there is not in the project. Or search the file: in PowerShell, inside the project folder:

> cd C:\CENG203\CENG203_Lab
>
> Select-String -Path CENG203_Lab.vcxproj -Pattern 'ClCompile Include\|ClInclude Include'

**Repair by hand** (a few lines of XML):

> **Step 1** Close the solution (File → Close Solution) or right-click the project → **Unload Project**.
>
> **Step 2** Open CENG203_Lab.vcxproj with Notepad (right-click → Open with → Notepad). Do not rename it.
>
> **Step 3** Find the block that contains \<ClCompile Include="main.cpp" /\>. Every .cpp of the project needs one such line; every .h needs a \<ClInclude …/\> line in the next block. Paths are relative to the folder of the .vcxproj and use backslashes. The complete Week 8 list:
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
> │ main.cpp ← ADD menu line 8 + case 8: runWeek08();
>
> ├── Labs\\
>
> │ Labs.h ← ADD void runWeek08();
>
> │ Week08.cpp ← NEW test code (given in A.4)
>
> ├── LinkedList\\ ... Heap\\ ← unchanged
>
> └── Hash\\ ← NEW folder
>
> HashFunctions.h/.cpp ← given + stubs: Q1
>
> HashTableChaining.h/.cpp ← given + stubs: Q2, Q7
>
> HashTableOpen.h/.cpp ← given + stubs: Q3, Q4, Q5, Q7
>
> **Step 1** In Labs.h add void runWeek08();. In main.cpp add cout \<\< " 8. Week 8 - Hashing and hash tables" \<\< endl; and case 8: runWeek08(); break;.
>
> **Step 2** Solution view, Show All Files on: right-click the project → Add → **New Folder** → Hash. Add the six files to it (Header File / C++ File) and type them from A.4. Every .cpp must appear in the Output window when you build – if not, A.2.
>
> **Step 3** Add Labs\Week08.cpp and type the test code of A.4.
>
> **Step 4** Build (Ctrl+Shift+B) → 1 succeeded → run (Ctrl+F5) → 8. The program prints the lines of Q1–Q5 and Q7 – all counts 0, all tables empty, every insert FAILED, every hash2 1, every probe sequence 0 0 0 …: correct for now, the bodies are stubs. The block of Q6 is switched off; you switch it on in Q6. Commit (Week 8 - setup).
>
> **Note:** The solution code of the programming questions is published after the lab in the course repository: https://github.com/rushout912/CENG203_Lab. Written answers are discussed in class – write your own first.

**A.4 Code to Type**

The three headers are complete – type them exactly, they are the contract between the files. The .cpp files contain the parts that are given plus a stub (// TODO) for every function you write in Part B. Week08.cpp is the test code: it prints one \[Qn\] block per question. The switch at its top keeps the block of Q6 hidden until you reach that question.

> ***Hash\HashFunctions.h (given)***
>
> \#pragma once
>
> \#include \<vector\>
>
> // Week 8: the hash function turns a key into a slot number
>
> // 0 ... tableSize-1. All keys in this lab are \>= 0 (Q1 d).
>
> int hashFunction(int key, int tableSize); // Q1: key % size
>
> // Q1: counts\[i\] = how many of the keys hash to slot i
>
> std::vector\<int\> bucketCounts(const std::vector\<int\>& keys,
>
> int tableSize);
>
> void printBuckets(const std::vector\<int\>& counts); // given
>
> ***Hash\HashFunctions.cpp (given: printBuckets; Q1 is two stubs)***
>
> \#include "HashFunctions.h"
>
> \#include \<iostream\>
>
> \#include \<iomanip\> // setw
>
> using namespace std;
>
> // ============================ Q1 ============================
>
> int hashFunction(int key, int tableSize)
>
> {
>
> return 0; // TODO: the remainder of the key
>
> }
>
> vector\<int\> bucketCounts(const vector\<int\>& keys, int tableSize)
>
> {
>
> vector\<int\> counts(tableSize, 0); // tableSize zeros
>
> // TODO: for every key add 1 to counts\[its slot\]
>
> return counts;
>
> }
>
> // ============================ given ============================
>
> void printBuckets(const vector\<int\>& counts)
>
> {
>
> int used = 0; // slots that got at least one key
>
> int most = 0; // the fullest slot
>
> cout \<\< " slot :";
>
> for (int i = 0; i \< (int)counts.size(); i++)
>
> cout \<\< setw(3) \<\< i;
>
> cout \<\< endl \<\< " count:";
>
> for (int c : counts) {
>
> cout \<\< setw(3) \<\< c;
>
> if (c \> 0)
>
> used++;
>
> if (c \> most)
>
> most = c;
>
> }
>
> cout \<\< " used " \<\< used \<\< " of " \<\< counts.size()
>
> \<\< ", max " \<\< most \<\< endl;
>
> }
>
> ***Hash\HashTableChaining.h (given)***
>
> \#pragma once
>
> \#include \<vector\>
>
> \#include \<list\>
>
> // Separate chaining: every slot holds a chain (a std::list) of all
>
> // keys whose hash is that slot. A collision makes a chain longer.
>
> class HashTableChaining
>
> {
>
> private:
>
> std::vector\<std::list\<int\>\> table; // table\[i\] = the chain of slot i
>
> int count; // keys stored
>
> public:
>
> HashTableChaining(int tableSize);
>
> bool insert(int key); // Q2: at the end of its chain;
>
> // false = already stored
>
> bool search(int key) const; // Q2: looks at ONE chain only
>
> int longestChain() const; // Q2
>
> bool remove(int key); // Q7: false = not found
>
> int size() const; // number of slots
>
> int keyCount() const; // number of keys
>
> double loadFactor() const; // keys / slots
>
> void printTable() const; // one line per slot
>
> };
>
> ***Hash\HashTableChaining.cpp (given: constructor and everything below the “given” line)***
>
> \#include "HashTableChaining.h"
>
> \#include "HashFunctions.h"
>
> \#include \<iostream\>
>
> \#include \<iomanip\>
>
> using namespace std;
>
> HashTableChaining::HashTableChaining(int tableSize)
>
> {
>
> table.resize(tableSize); // tableSize empty chains
>
> count = 0;
>
> }
>
> // ============================ Q2 ============================
>
> bool HashTableChaining::insert(int key)
>
> {
>
> return false; // TODO: search first, then
>
> } // push_back on its chain
>
> bool HashTableChaining::search(int key) const
>
> {
>
> return false; // TODO: walk ONE chain
>
> }
>
> int HashTableChaining::longestChain() const
>
> {
>
> return 0; // TODO: the largest chain size()
>
> }
>
> // ============================ Q7 ============================
>
> bool HashTableChaining::remove(int key)
>
> {
>
> return false; // TODO: list::remove, count--
>
> }
>
> // ============================ given ============================
>
> int HashTableChaining::size() const
>
> {
>
> return (int)table.size();
>
> }
>
> int HashTableChaining::keyCount() const
>
> {
>
> return count;
>
> }
>
> double HashTableChaining::loadFactor() const
>
> {
>
> return (double)count / size(); // (double): no integer division
>
> }
>
> void HashTableChaining::printTable() const
>
> {
>
> for (int i = 0; i \< size(); i++) {
>
> cout \<\< setw(4) \<\< i \<\< ":";
>
> bool first = true;
>
> for (int k : table\[i\]) {
>
> cout \<\< (first ? " " : " -\> ") \<\< k;
>
> first = false;
>
> }
>
> cout \<\< endl;
>
> }
>
> }
>
> ***Hash\HashTableOpen.h (given)***
>
> \#pragma once
>
> \#include \<vector\>
>
> const int EMPTY_SLOT = -1; // a slot that was never used
>
> const int DELETED_SLOT = -2; // a removed key: a tombstone (Q7)
>
> // Open addressing: the keys are stored in the table itself. When the
>
> // home slot is taken, the key tries other slots - its PROBE SEQUENCE.
>
> // Linear, quadratic and double hashing differ only in probeIndex().
>
> class HashTableOpen
>
> {
>
> public:
>
> enum Mode { LINEAR, QUADRATIC, DOUBLE_HASH };
>
> private:
>
> std::vector\<int\> table; // a key, EMPTY_SLOT or DELETED_SLOT
>
> Mode mode;
>
> int R; // the prime of hash2 (Q5)
>
> int count; // keys stored
>
> public:
>
> HashTableOpen(int tableSize, Mode probeMode, int r = 7);
>
> int hash1(int key) const; // the home slot
>
> int hash2(int key) const; // Q5: the step, 1 ... R
>
> int probeIndex(int key, int i) const; // Q3-Q5: slot of probe i
>
> bool insert(int key, int& probes); // Q3: false = already
>
> // stored or no free slot
>
> bool search(int key, int& probes) const; // Q3
>
> bool remove(int key); // Q7: leaves a tombstone
>
> int size() const; // number of slots
>
> int keyCount() const;
>
> double loadFactor() const;
>
> void printTable() const;
>
> void printProbeSequence(int key) const; // Q4, Q5
>
> };
>
> ***Hash\HashTableOpen.cpp (given: constructor, hash1 and everything below the “given” line)***
>
> \#include "HashTableOpen.h"
>
> \#include "HashFunctions.h"
>
> \#include \<iostream\>
>
> \#include \<iomanip\>
>
> using namespace std;
>
> HashTableOpen::HashTableOpen(int tableSize, Mode probeMode, int r)
>
> {
>
> table.assign(tableSize, EMPTY_SLOT); // every slot starts empty
>
> mode = probeMode;
>
> R = r;
>
> count = 0;
>
> }
>
> int HashTableOpen::hash1(int key) const
>
> {
>
> return hashFunction(key, size()); // Q1's function
>
> }
>
> // ============================ Q3 ============================
>
> int HashTableOpen::probeIndex(int key, int i) const
>
> {
>
> int h = hash1(key);
>
> switch (mode) {
>
> case LINEAR: // Q3
>
> return h; // TODO: (h + i) % size()
>
> case QUADRATIC: // Q4
>
> return h; // TODO
>
> case DOUBLE_HASH: // Q5
>
> return h; // TODO
>
> }
>
> return h; // never reached
>
> }
>
> bool HashTableOpen::insert(int key, int& probes)
>
> {
>
> probes = 0;
>
> return false; // TODO: the probe loop
>
> }
>
> bool HashTableOpen::search(int key, int& probes) const
>
> {
>
> probes = 0;
>
> return false; // TODO: the probe loop
>
> }
>
> // ============================ Q5 ============================
>
> int HashTableOpen::hash2(int key) const
>
> {
>
> return 1; // TODO: R - key % R
>
> }
>
> // ============================ Q7 ============================
>
> bool HashTableOpen::remove(int key)
>
> {
>
> return false; // TODO: leave a tombstone
>
> }
>
> // ============================ given ============================
>
> int HashTableOpen::size() const
>
> {
>
> return (int)table.size();
>
> }
>
> int HashTableOpen::keyCount() const
>
> {
>
> return count;
>
> }
>
> double HashTableOpen::loadFactor() const
>
> {
>
> return (double)count / size();
>
> }
>
> void HashTableOpen::printTable() const
>
> {
>
> cout \<\< " slot:";
>
> for (int i = 0; i \< size(); i++)
>
> cout \<\< setw(4) \<\< i;
>
> cout \<\< endl \<\< " key :";
>
> for (int value : table) {
>
> if (value == EMPTY_SLOT)
>
> cout \<\< " .";
>
> else if (value == DELETED_SLOT)
>
> cout \<\< " X";
>
> else
>
> cout \<\< setw(4) \<\< value;
>
> }
>
> cout \<\< endl;
>
> }
>
> void HashTableOpen::printProbeSequence(int key) const
>
> {
>
> vector\<bool\> seen(size(), false);
>
> int distinct = 0;
>
> for (int i = 0; i \< size(); i++) {
>
> int index = probeIndex(key, i);
>
> cout \<\< index \<\< " ";
>
> if (!seen\[index\]) {
>
> seen\[index\] = true;
>
> distinct++;
>
> }
>
> }
>
> cout \<\< " distinct slots = " \<\< distinct;
>
> }
>
> ***Labs\Week08.cpp (given: the test code – type it completely)***
>
> \#include "Labs.h"
>
> \#include "../Hash/HashFunctions.h"
>
> \#include "../Hash/HashTableChaining.h"
>
> \#include "../Hash/HashTableOpen.h"
>
> \#include \<iostream\>
>
> \#include \<iomanip\>
>
> \#include \<vector\>
>
> using namespace std;
>
> // Q6 is a prediction question: its block stays switched off until
>
> // your predictions are written down. Then change false to true.
>
> const bool SHOW_Q6 = false;
>
> // Q1: prints the keys and how they spread over tableSize slots
>
> void w8Buckets(const vector\<int\>& keys, int tableSize)
>
> {
>
> cout \<\< "\[Q1\] keys";
>
> for (int k : keys)
>
> cout \<\< " " \<\< k;
>
> cout \<\< ", table size " \<\< tableSize \<\< ":" \<\< endl;
>
> printBuckets(bucketCounts(keys, tableSize));
>
> }
>
> // Q3-Q5, Q7: inserts the keys one by one, prints the probes of each
>
> void w8InsertAll(const char\* tag, HashTableOpen& t,
>
> const vector\<int\>& keys)
>
> {
>
> int total = 0;
>
> int most = 0;
>
> cout \<\< tag \<\< " probes ";
>
> for (int k : keys) {
>
> int probes = 0;
>
> bool ok = t.insert(k, probes);
>
> cout \<\< " " \<\< k \<\< ":" \<\< probes;
>
> if (!ok)
>
> cout \<\< " FAILED";
>
> total += probes;
>
> if (probes \> most)
>
> most = probes;
>
> }
>
> cout \<\< endl \<\< tag \<\< " total " \<\< total \<\< " max " \<\< most
>
> \<\< " load factor " \<\< t.loadFactor() \<\< endl;
>
> t.printTable();
>
> }
>
> // Q2, Q6: n different pseudo-random keys - the same on every computer
>
> vector\<int\> w8RandomKeys(int n)
>
> {
>
> vector\<int\> keys;
>
> unsigned int x = 1223; // the seed
>
> while ((int)keys.size() \< n) {
>
> x = x \* 1103515245u + 12345u; // unsigned: wraps around
>
> int key = (int)(x \>\> 8) % 100000; // 0 ... 99999
>
> bool isNew = true;
>
> for (int k : keys)
>
> if (k == key)
>
> isNew = false;
>
> if (isNew)
>
> keys.push_back(key);
>
> }
>
> return keys;
>
> }
>
> // Q6: the first n keys into 1009 slots - average and max probes
>
> void w8Measure(const vector\<int\>& keys, int n)
>
> {
>
> const HashTableOpen::Mode modes\[\] = { HashTableOpen::LINEAR,
>
> HashTableOpen::QUADRATIC, HashTableOpen::DOUBLE_HASH };
>
> cout \<\< "\[Q6\] " \<\< (double)n / 1009;
>
> for (HashTableOpen::Mode m : modes) {
>
> HashTableOpen t(1009, m, 97); // R = 97, far below 1009
>
> int total = 0;
>
> int most = 0;
>
> int failed = 0;
>
> for (int i = 0; i \< n; i++) {
>
> int probes = 0;
>
> if (!t.insert(keys\[i\], probes))
>
> failed++;
>
> total += probes;
>
> if (probes \> most)
>
> most = probes;
>
> }
>
> cout \<\< setw(8) \<\< (double)total / n \<\< " /" \<\< setw(4) \<\< most;
>
> if (failed \> 0)
>
> cout \<\< " (" \<\< failed \<\< " failed)";
>
> }
>
> HashTableChaining c(1009);
>
> for (int i = 0; i \< n; i++)
>
> c.insert(keys\[i\]);
>
> cout \<\< setw(12) \<\< c.longestChain() \<\< endl;
>
> }
>
> void runWeek08()
>
> {
>
> cout \<\< "--- Week 8: Hashing and Hash Tables ---" \<\< endl;
>
> ios::fmtflags oldFlags = cout.flags(); // restored at the end
>
> streamsize oldPrecision = cout.precision();
>
> cout \<\< boolalpha \<\< fixed \<\< setprecision(2);
>
> vector\<int\> keys = { 23, 43, 12, 56, 99, 21 };
>
> vector\<int\> fives = { 15, 25, 35, 45, 55, 65 };
>
> vector\<int\> elevens = { 11, 22, 33, 44, 55, 66, 77 }; // all home 0
>
> // ---------- Q1: the hash function ----------
>
> cout \<\< "\[Q1\] hashFunction(23, 10) = " \<\< hashFunction(23, 10)
>
> \<\< " hashFunction(23, 11) = " \<\< hashFunction(23, 11) \<\< endl;
>
> w8Buckets(keys, 10);
>
> w8Buckets(keys, 11);
>
> w8Buckets(fives, 10);
>
> w8Buckets(fives, 11);
>
> // ---------- Q2: separate chaining ----------
>
> HashTableChaining chain(11);
>
> for (int k : keys)
>
> chain.insert(k);
>
> bool ok = chain.insert(21);
>
> cout \<\< "\[Q2\] insert(21) again = " \<\< ok \<\< endl;
>
> chain.printTable();
>
> cout \<\< "\[Q2\] search(56) = " \<\< chain.search(56)
>
> \<\< " search(34) = " \<\< chain.search(34) \<\< endl;
>
> cout \<\< "\[Q2\] keys " \<\< chain.keyCount() \<\< " load factor "
>
> \<\< chain.loadFactor() \<\< " longest chain "
>
> \<\< chain.longestChain() \<\< endl;
>
> vector\<int\> many = w8RandomKeys(1000);
>
> const int counts\[\] = { 11, 22, 55, 110 };
>
> for (int n : counts) {
>
> HashTableChaining big(11);
>
> for (int i = 0; i \< n; i++)
>
> big.insert(many\[i\]);
>
> cout \<\< "\[Q2\] " \<\< setw(3) \<\< n \<\< " keys in 11 slots: "
>
> \<\< "load factor " \<\< big.loadFactor()
>
> \<\< " longest chain " \<\< big.longestChain() \<\< endl;
>
> }
>
> // ---------- Q3: linear probing ----------
>
> HashTableOpen linear(11, HashTableOpen::LINEAR);
>
> w8InsertAll("\[Q3\]", linear, keys);
>
> int probes = 0;
>
> bool found = linear.search(56, probes); // first search, then
>
> cout \<\< "\[Q3\] search(56) = " \<\< found // print: Week 5 rule
>
> \<\< " (" \<\< probes \<\< " probes)";
>
> found = linear.search(34, probes);
>
> cout \<\< " search(34) = " \<\< found \<\< " (" \<\< probes \<\< " probes)"
>
> \<\< endl;
>
> HashTableOpen linear2(11, HashTableOpen::LINEAR);
>
> w8InsertAll("\[Q3\]", linear2, elevens);
>
> // ---------- Q4: quadratic probing ----------
>
> HashTableOpen quad(11, HashTableOpen::QUADRATIC);
>
> w8InsertAll("\[Q4\]", quad, keys);
>
> HashTableOpen quad2(11, HashTableOpen::QUADRATIC);
>
> w8InsertAll("\[Q4\]", quad2, elevens);
>
> cout \<\< "\[Q4\] probe sequence of 77: ";
>
> quad2.printProbeSequence(77);
>
> cout \<\< endl;
>
> // ---------- Q5: double hashing ----------
>
> HashTableOpen dbl(11, HashTableOpen::DOUBLE_HASH); // R = 7
>
> cout \<\< "\[Q5\] hash2(12) = " \<\< dbl.hash2(12) \<\< " hash2(56) = "
>
> \<\< dbl.hash2(56) \<\< " hash2(21) = " \<\< dbl.hash2(21) \<\< endl;
>
> w8InsertAll("\[Q5\]", dbl, keys);
>
> HashTableOpen dbl2(11, HashTableOpen::DOUBLE_HASH);
>
> w8InsertAll("\[Q5\]", dbl2, elevens);
>
> HashTableOpen dbl10(10, HashTableOpen::DOUBLE_HASH); // NOT prime
>
> w8InsertAll("\[Q5\]", dbl10, { 13, 18, 23 });
>
> cout \<\< "\[Q5\] size 10, sequence of 23: ";
>
> dbl10.printProbeSequence(23);
>
> cout \<\< endl \<\< "\[Q5\] size 11, sequence of 23: ";
>
> dbl.printProbeSequence(23);
>
> cout \<\< endl;
>
> // ---------- Q6: the table gets full (needs SHOW_Q6) ----------
>
> if (SHOW_Q6) {
>
> cout \<\< "\[Q6\] linear quadratic double"
>
> \<\< " chaining" \<\< endl;
>
> cout \<\< "\[Q6\] load avg / max avg / max avg / max"
>
> \<\< " longest" \<\< endl;
>
> const int sizes\[\] = { 252, 505, 757, 908, 999 };
>
> for (int n : sizes)
>
> w8Measure(many, n);
>
> }
>
> // ---------- Q7: remove ----------
>
> ok = linear.remove(12);
>
> bool again = linear.remove(12);
>
> cout \<\< "\[Q7\] remove(12) = " \<\< ok \<\< " remove(12) again = " \<\< again
>
> \<\< endl;
>
> linear.printTable();
>
> found = linear.search(56, probes);
>
> cout \<\< "\[Q7\] search(56) = " \<\< found \<\< " (" \<\< probes \<\< " probes)";
>
> found = linear.search(21, probes);
>
> cout \<\< " search(21) = " \<\< found \<\< " (" \<\< probes \<\< " probes)"
>
> \<\< endl;
>
> found = linear.search(34, probes);
>
> cout \<\< "\[Q7\] search(34) = " \<\< found \<\< " (" \<\< probes \<\< " probes)"
>
> \<\< endl;
>
> w8InsertAll("\[Q7\]", linear, { 34 });
>
> ok = chain.remove(12);
>
> cout \<\< "\[Q7\] chaining: remove(12) = " \<\< ok \<\< " search(56) = "
>
> \<\< chain.search(56) \<\< " keys " \<\< chain.keyCount() \<\< endl;
>
> cout.flags(oldFlags);
>
> cout.precision(oldPrecision);
>
> }
>
> ***Labs\Labs.h and main.cpp – the lines to add***
>
> // Labs.h: one more prototype at the end
>
> void runWeek08();
>
> // main.cpp: inside the menu, after the Week 7 line ...
>
> cout \<\< " 8. Week 8 - Hashing and hash tables" \<\< endl;
>
> // ... and inside the switch, after case 7
>
> case 8: runWeek08(); break;

**A.5 Recap – Hashing on One Page**

A hash table stores every key in (or near) the slot that a **hash function** computes from the key itself. A search computes the same slot and looks there – so on average it needs about one look, however many keys the table holds. In this lab the hash function is the remainder: with 11 slots the key 56 goes to slot 56 % 11 = 1. There are far more possible keys than slots, so two keys will sooner or later want the same slot: a **collision**. A hash table is defined by its answer to collisions.

| **Term**             | **Meaning**                                                                     | **Example in this lab**           |
|----------------------|---------------------------------------------------------------------------------|-----------------------------------|
| hash function        | turns a key into a slot number 0 … m−1; the same key always gives the same slot | key % 11                          |
| home slot            | the slot the hash function gives                                                | home of 56 = 1                    |
| collision            | two keys with the same home slot                                                | 23, 12 and 56 → slot 1            |
| load factor λ        | keys / slots – how full the table is                                            | 6 keys in 11 slots: λ = 0.55      |
| separate chaining    | every slot holds a linked list; colliding keys share it                         | slot 1: 23 → 12 → 56              |
| open addressing      | one key per slot; on a collision the key tries other slots                      | linear, quadratic, double hashing |
| probe                | one look at one slot (the first look at the home slot counts too)               | 21 needs 6 probes in Q3           |
| primary clustering   | runs of full slots grow and merge; a key that lands in a run walks to its end   | linear probing                    |
| secondary clustering | keys with the same home slot follow the same probe sequence                     | quadratic probing                 |
| tombstone            | the mark of a removed key in open addressing: “a key was here, keep looking”    | DELETED_SLOT, printed X           |
| rehashing            | build a bigger table and insert every key again                                 | when λ passes a limit             |

The three open-addressing methods differ only in the slot of probe number i = 0, 1, 2, … – the key 21 in a table of 11 slots:

> probe i 0 1 2 3 4 key 21, 11 slots
>
> linear (h + i) 10 0 1 2 3 h = 21 % 11 = 10
>
> quadratic (h + i\*i) 10 0 3 8 4
>
> double (h + i\*h2) 10 6 2 9 5 h2 = 7 - 21 % 7 = 7
>
> every slot number is taken % 11

| **Structure**                        | **Search: average** | **Search: worst case**                  |
|--------------------------------------|---------------------|-----------------------------------------|
| unsorted list (Week 3)               | O(n)                | O(n)                                    |
| balanced binary search tree (Week 6) | O(log n)            | O(log n)                                |
| hash table with a small load factor  | O(1)                | O(n) – all keys in one chain or one run |

> **Tip:** \#include \<list\> gives you std::list\<int\> – the doubly linked list of Week 3, ready made. push_back(x) appends, remove(x) unlinks every node holding x, size() counts the nodes, and for (int k : chain) walks the list. std::vector\<std::list\<int\>\> table; is an array of lists; table.resize(11) creates 11 empty lists.

**Checkpoint before Part B:**

> ☐ Hash\\ folder with six files, Week08.cpp, menu option 8 – build succeeds; the lines of Q1–Q5 and Q7 print (0, empty tables, FAILED, sequences 0 0 0 …).
>
> ☐ Committed Week 8 - setup.

# **PART B – QUESTIONS**

Questions are ordered from easy to hard. Implement each function in the file named in the question, build, run menu option 8 and compare with the expected output. Write the answers to the lettered sub-questions in the boxes. The solution code is published after the lab at https://github.com/rushout912/CENG203_Lab – the written answers are yours.

1.  **The Hash Function and Its Distribution (easy) *(10 pts)***

> In Hash\HashFunctions.cpp implement hashFunction – it returns key % tableSize, the remainder, which lies between 0 and tableSize - 1 for every key \>= 0 – and bucketCounts: the vector counts of tableSize zeros is given; add 1 to counts\[hashFunction(key, tableSize)\] for every key and return counts. printBuckets (given) prints the result. Week08.cpp spreads two key lists over 10 slots and over 11 slots.
>
> ***Expected output***
>
> \[Q1\] hashFunction(23, 10) = 3 hashFunction(23, 11) = 1
>
> \[Q1\] keys 23 43 12 56 99 21, table size 10:
>
> slot : 0 1 2 3 4 5 6 7 8 9
>
> count: 0 1 1 2 0 0 1 0 0 1 used 5 of 10, max 2
>
> \[Q1\] keys 23 43 12 56 99 21, table size 11:
>
> slot : 0 1 2 3 4 5 6 7 8 9 10
>
> count: 1 3 0 0 0 0 0 0 0 0 2 used 3 of 11, max 3
>
> \[Q1\] keys 15 25 35 45 55 65, table size 10:
>
> slot : 0 1 2 3 4 5 6 7 8 9
>
> count: 0 0 0 0 0 6 0 0 0 0 used 1 of 10, max 6
>
> \[Q1\] keys 15 25 35 45 55 65, table size 11:
>
> slot : 0 1 2 3 4 5 6 7 8 9 10
>
> count: 1 1 1 1 1 0 0 0 0 0 1 used 6 of 11, max 1
>
> **a)** Fill in the table for the keys 23 43 12 56 99 21. Which table spreads these six keys better – 10 slots or 11?

|                          | **10 slots** | **11 slots** |
|--------------------------|--------------|--------------|
| slots used               |              |              |
| collisions (slot: keys)  |              |              |
| keys in the fullest slot |              |              |

> **b)** Now the keys 15 25 35 45 55 65. What does the 10-slot table do with them, and why? What does the 11-slot table do?
>
> **c)** A prime table size is the usual advice, yet the prime lost in a). Which kind of key list does a prime size protect against? (Hint: what do the keys of b) have in common with the number 10?) Does a) prove that 11 is a bad choice? Give six keys that the 11-slot table puts into **one** slot.
>
> **d)** What does hashFunction(-23, 11) return in C++? What would a table do with that slot number? Give a formula that always returns 0 … tableSize-1, and say why the open-addressing table of this lab must refuse negative keys anyway.

2.  **Separate Chaining (easy) *(10 pts)***

> In Hash\HashTableChaining.cpp implement insert, search and longestChain. The table is a vector of std::list\<int\>: slot i holds the chain of all keys whose hash is i. insert returns false for a negative key or a key that is already stored (call search); otherwise it appends the key to the chain of its slot (push_back), counts it and returns true. search walks **only** the chain of hashFunction(key, size()). longestChain returns the largest size() of all chains. Week08.cpp inserts the keys 23 43 12 56 99 21 into 11 slots and tries 21 a second time; then it fills four more 11-slot tables with 11, 22, 55 and 110 pseudo-random keys.
>
> ***Expected output***
>
> \[Q2\] insert(21) again = false
>
> 0: 99
>
> 1: 23 -\> 12 -\> 56
>
> 2:
>
> 3:
>
> 4:
>
> 5:
>
> 6:
>
> 7:
>
> 8:
>
> 9:
>
> 10: 43 -\> 21
>
> \[Q2\] search(56) = true search(34) = false
>
> \[Q2\] keys 6 load factor 0.55 longest chain 3
>
> \[Q2\] 11 keys in 11 slots: load factor 1.00 longest chain 3
>
> \[Q2\] 22 keys in 11 slots: load factor 2.00 longest chain 5
>
> \[Q2\] 55 keys in 11 slots: load factor 5.00 longest chain 9
>
> \[Q2\] 110 keys in 11 slots: load factor 10.00 longest chain 14
>
> **a)** Which slots have collisions, and what is in their chains? How long is the longest chain? Why is 23 the first key of the chain in slot 1, and why does insert call search before push_back?
>
> **b)** search(34) returns false. With which keys does it compare 34? How many comparisons would the same search need in the linked list of Week 3, and in a balanced BST (Week 6), if they held the same six keys? And with 1 000 000 keys?
>
> **c)** The last four lines simulate a table that is getting “full”. How long is a chain on average at load factor λ, and why is the longest chain always longer than the average? Can a chained table ever be full? What happens to the speed of search, and what does a real hash table do when λ passes about 1?

3.  **Open Addressing: Linear Probing (medium) *(15 pts)***

> Open addressing stores the keys in the table itself: a vector\<int\> in which EMPTY_SLOT (−1) marks a slot that was never used. When the home slot hash1(key) is taken, the key tries the slots of its **probe sequence**: probeIndex(key, 0), probeIndex(key, 1), … In Hash\HashTableOpen.cpp implement:

- the LINEAR case of probeIndex: (h + i) % size() – the next slot, and after the last slot slot 0 again;

- insert: return false at once for a negative key (−1 and −2 are markers). Then for i = 0 … size()-1: index = probeIndex(key, i), probes++; if the slot holds the key, return false (already stored); if it is EMPTY_SLOT, store the key, count it, return true. After size() probes without success return false;

- search: the same loop – it returns true when it meets the key and false as soon as it meets an EMPTY_SLOT.

> A **probe** is one look at one slot; the first look at the home slot counts too. Week08.cpp inserts the six keys into 11 slots, then seven keys that all have the home slot 0.
>
> ***Expected output***
>
> \[Q3\] probes 23:1 43:1 12:2 56:3 99:1 21:6
>
> \[Q3\] total 14 max 6 load factor 0.55
>
> slot: 0 1 2 3 4 5 6 7 8 9 10
>
> key : 99 23 12 56 21 . . . . . 43
>
> \[Q3\] search(56) = true (3 probes) search(34) = false (5 probes)
>
> \[Q3\] probes 11:1 22:2 33:3 44:4 55:5 66:6 77:7
>
> \[Q3\] total 28 max 7 load factor 0.64
>
> slot: 0 1 2 3 4 5 6 7 8 9 10
>
> key : 11 22 33 44 55 66 77 . . . .
>
> **a)** Trace the six insertions by hand: the output shows the probe counts, the table asks for the slots.

| **Key** | **Home slot** | **Slots tried, in order** | **Final slot** | **Probes** |
|---------|---------------|---------------------------|----------------|------------|
| 23      |               |                           |                |            |
| 43      |               |                           |                |            |
| 12      |               |                           |                |            |
| 56      |               |                           |                |            |
| 99      |               |                           |                |            |
| 21      |               |                           |                |            |

> **b)** A **cluster** is a run of full slots without a gap. Where is the cluster of the first table (first slot, last slot, length)? How did 21 end up in slot 4 although its home is slot 10, and why did it need 6 probes although only one other key shares its home slot?
>
> **c)** Look again at 21 in the first table: it had to walk past keys from other home slots. Why does linear probing cause **primary clustering**, and why does a long cluster grow faster than a short one? (The second table shows the extreme case: all keys share home slot 0, and the k-th key needs k probes.)
>
> **d)** Why may search give up at the first EMPTY_SLOT? And why does insert need the limit of size() probes – what would while (table\[index\] != EMPTY_SLOT) index = (index + 1) % size(); do on a full table?

4.  **Quadratic Probing (medium) *(15 pts)***

> Implement the QUADRATIC case of probeIndex: (h + i \* i) % size() – the key jumps 1, 4, 9, 16, … slots away from its home instead of walking to the next slot. insert and search stay as they are. Week08.cpp repeats both experiments of Q3 and prints the probe sequence of the key 77.
>
> ***Expected output***
>
> \[Q4\] probes 23:1 43:1 12:2 56:3 99:1 21:3
>
> \[Q4\] total 11 max 3 load factor 0.55
>
> slot: 0 1 2 3 4 5 6 7 8 9 10
>
> key : 99 23 12 21 . 56 . . . . 43
>
> \[Q4\] probes 11:1 22:2 33:3 44:4 55:5 66:6 77:11 FAILED
>
> \[Q4\] total 32 max 11 load factor 0.55
>
> slot: 0 1 2 3 4 5 6 7 8 9 10
>
> key : 11 22 . 66 33 55 . . . 44 .
>
> \[Q4\] probe sequence of 77: 0 1 4 9 5 3 3 5 9 4 1 distinct slots = 6
>
> **a)** Trace the three keys that collide.

| **Key** | **Home slot** | **Slots tried, in order** | **Final slot** |
|---------|---------------|---------------------------|----------------|
| 12      |               |                           |                |
| 56      |               |                           |                |
| 21      |               |                           |                |

> **b)** Compare with Q3: total probes, maximum, and the table. Is clustering reduced? Give your evidence.
>
> **c)** The key 77 **failed** although 5 of the 11 slots are empty. Explain with the probe-sequence line: why does the sequence reach only 6 different slots? Under which condition does quadratic probing always find a free slot, and was it met here?
>
> **d)** The keys 11 … 66 needed 1, 2, 3, 4, 5, 6 probes – exactly as many as with linear probing. Why does quadratic probing not help keys that share a home slot (**secondary clustering**)?

5.  **Double Hashing (medium–hard) *(15 pts)***

> Double hashing takes the step from a **second** hash function: hash2(key) = R - key % R, where R is a prime smaller than the table size (R = 7 here). The step lies between 1 and R, and the probe sequence is (h + i \* hash2(key)) % size(). Implement hash2 and the DOUBLE_HASH case of probeIndex. Week08.cpp repeats both experiments, then inserts 13, 18 and 23 into a table of **10** slots, and prints the probe sequence of 23 for 10 and for 11 slots.
>
> ***Expected output***
>
> \[Q5\] hash2(12) = 2 hash2(56) = 7 hash2(21) = 7
>
> \[Q5\] probes 23:1 43:1 12:2 56:2 99:1 21:2
>
> \[Q5\] total 9 max 2 load factor 0.55
>
> slot: 0 1 2 3 4 5 6 7 8 9 10
>
> key : 99 23 . 12 . . 21 . 56 . 43
>
> \[Q5\] probes 11:1 22:2 33:2 44:2 55:2 66:2 77:2
>
> \[Q5\] total 13 max 2 load factor 0.64
>
> slot: 0 1 2 3 4 5 6 7 8 9 10
>
> key : 11 55 33 . 66 44 22 77 . . .
>
> \[Q5\] probes 13:1 18:1 23:10 FAILED
>
> \[Q5\] total 12 max 10 load factor 0.20
>
> slot: 0 1 2 3 4 5 6 7 8 9
>
> key : . . . 13 . . . . 18 .
>
> \[Q5\] size 10, sequence of 23: 3 8 3 8 3 8 3 8 3 8 distinct slots = 2
>
> \[Q5\] size 11, sequence of 23: 1 6 0 5 10 4 9 3 8 2 7 distinct slots = 11
>
> **a)** Collect the results of Q3, Q4 and Q5 (total probes / maximum).

| **Keys**                      | **Linear** | **Quadratic** | **Double hashing** |
|-------------------------------|------------|---------------|--------------------|
| 23 43 12 56 99 21             |            |               |                    |
| 11 22 33 44 55 66 77 (home 0) |            |               |                    |

> **b)** Why does double hashing reduce clustering so much – both kinds? Use the keys 11 … 77 as your evidence.
>
> **c)** In the 10-slot table the key 23 failed although 8 slots are empty. Explain it with hash2(23) and the greatest common divisor of the step and the table size. Which steps 1 … 7 are safe for 10 slots? Why is every step safe for 11 slots, and why must R be smaller than the table size?
>
> **d)** hash2 is R - key % R, not simply key % R. Why must the step never be 0?

6.  **When the Table Gets Full (hard) *(15 pts)***

> No new code. The \[Q6\] block inserts the first n of 1000 pseudo-random keys into four tables of 1009 slots (a prime; R = 97 for double hashing) – n = 252, 505, 757, 908 and 999, so the load factor λ grows from 0.25 to 0.99. For each open-addressing method it prints the average and the largest number of probes per insert; for a chained table of the same size it prints the longest chain. The block is switched off (SHOW_Q6 = false), so nothing has been printed yet.
>
> **a)** **Before you switch it on**, predict: at λ = 0.90, which method needs the most probes per insert and which the fewest? Will any insert fail? Write your prediction down.
>
> Now set SHOW_Q6 to true at the top of Week08.cpp, build and run. The block starts with these two lines and prints one more line for every load factor:
>
> \[Q6\] linear quadratic double chaining
>
> \[Q6\] load avg / max avg / max avg / max longest
>
> **b)** Copy the measured numbers into the table (average / max probes per insert).

| **λ** | **Linear** | **Quadratic** | **Double hashing** | **Longest chain** |
|-------|------------|---------------|--------------------|-------------------|
| 0.25  |            |               |                    |                   |
| 0.50  |            |               |                    |                   |
| 0.75  |            |               |                    |                   |
| 0.90  |            |               |                    |                   |
| 0.99  |            |               |                    |                   |

> **c)** Linear probing stays below 1.5 probes up to λ = 0.5 and then explodes – look at its maximum at 0.99. Explain the curve with clusters.
>
> **d)** On these random keys quadratic probing and double hashing are close. Where did double hashing clearly win in Q5 a), and what does that tell you about random keys versus keys with a pattern?
>
> **e)** At which load factor would you rebuild (rehash) each kind of table, and how is that done? The chained table never fails – so why not use chaining always?

7.  **Removing Keys – Tombstones (hard) *(20 pts)***

> Implement two remove functions. HashTableChaining::remove: return false if search does not find the key; otherwise unlink it from its chain (table\[index\].remove(key)), subtract it from the count (count--) and return true. HashTableOpen::remove: walk the probe sequence exactly like search; when you meet the key, write DELETED_SLOT (−2) into its slot – a **tombstone**, not EMPTY_SLOT – do count-- and return true; return false at an EMPTY_SLOT or after size() probes. search needs no change: a tombstone is neither the key nor EMPTY_SLOT, so the walk goes on. Week08.cpp removes 12 from the linear table of Q3, searches again and inserts 34.
>
> ***Expected output***
>
> \[Q7\] remove(12) = true remove(12) again = false
>
> slot: 0 1 2 3 4 5 6 7 8 9 10
>
> key : 99 23 X 56 21 . . . . . 43
>
> \[Q7\] search(56) = true (3 probes) search(21) = true (6 probes)
>
> \[Q7\] search(34) = false (5 probes)
>
> \[Q7\] probes 34:5
>
> \[Q7\] total 5 max 5 load factor 0.55
>
> slot: 0 1 2 3 4 5 6 7 8 9 10
>
> key : 99 23 X 56 21 34 . . . . 43
>
> \[Q7\] chaining: remove(12) = true search(56) = true keys 5
>
> **a)** Why must remove leave a tombstone? Show what search(56) and search(21) would do if slot 2 were an EMPTY_SLOT after the removal.
>
> **Try it:** In HashTableOpen::remove write EMPTY_SLOT instead of DELETED_SLOT, build and run. Compare the \[Q7\] lines with the expected output, then undo the change.
>
> **b)** Which \[Q7\] lines changed in the Try it, and how? What would insert(56) have done right after the faulty removal?
>
> **c)** insert(34) put 34 into slot 5, not into slot 2 where the tombstone is. Why is that correct but wasteful? Describe how insert could reuse the first tombstone on its path – and why it must still walk on until it meets an EMPTY_SLOT before it stores the key there.
>
> **d)** What happens to a table after thousands of inserts and removes – what do the tombstones do to search and to insert? How does rehashing clean up? Why does remove in the chained table need no tombstone at all?
>
> **e)** Commit and push (Week 8 - hashing). Write your repository URL here:
