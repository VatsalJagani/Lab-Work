# Lab Work

My lab work from college, 2014 to 2017, kept as an archive.

| Subject | What's inside | Tools |
| --- | --- | --- |
| [Algorithms](Algorithms) | Dijkstra, Kruskal, N-Queens, sum of subsets, branch and bound, profiling with gprof | C |
| [Data structures](Data%20structures) | Stacks, queues, linked lists, BST, graphs, hashing, sorting, heaps | C |
| [Java](Java) | OOP basics, exceptions, packages, threads, file I/O, AWT and applets | Java |
| [Advance Java](Advance%20Java) | JDBC, RMI, servlets, listeners, sessions, filters, JSP, JavaBeans, JSTL | Java EE, NetBeans, GlassFish |
| [PHP](PHP) | Forms, cookies, sessions, MySQL with PDO, SQL injection and prepared statements, CAPTCHA | PHP, MySQL |
| [Database Systems](Database%20Systems) | DDL and DML, constraints, indexes, triggers, sequences, reports | SQL, Oracle |
| [Operating System](Operating%20System) | `ls`, `pwd` and `ps` clones, `fork`, threads, synchronization | C, POSIX |
| [Computer Network](Computer%20Network) | Serial port chat, transmitter and receiver, Dijkstra routing | C, RS-232 |
| [Network Information Security](Network%20Information%20Security) | Classic ciphers, DES, Diffie-Hellman, ECC, PRNGs, steganography | C, MATLAB |
| [Compiler Constuction](Compiler%20Constuction) | Finite automata, Lex scanners, operator precedence parsing | C, Lex |
| [Image Processing](Image%20Processing) | Intensity transforms, bit planes, thresholding, spatial filters | MATLAB |
| [Artificial Intelligence](Artificial%20Intelligence) | Rule-based expert systems, facts and recursion | Turbo Prolog |
| [Computer Organisation](Computer%20Organisation) | 8085 instruction notes, RISC and CISC, cache coherence | Notes |
| [Object Oriented Software Engineering](Object%20Oriented%20Software%20Engineering) | Use case, class, activity, state and collaboration diagrams, design patterns | UMLet |

## Run a lab

```sh
gcc "Data structures/Lab 6/binsearchtree.c" -o bst && ./bst       # C
javac -d out "Java/Lab 7/1/MyThreadDemo.java" && java -cp out MyThreadDemo   # Java
php -S localhost:8000 -t PHP/lab2                                  # PHP, then open localhost:8000
flex "Compiler Constuction/cc3/1.l" && gcc lex.yy.c -o scanner -lfl  # Lex
```

- The serial port labs need the header next to them: `gcc -I "Computer Network/cn2/CN_2017" ...`.
- The `Advance Java` projects open in NetBeans or any IDE that reads NetBeans projects.
- The `.m` files run in MATLAB or GNU Octave with the image package.

## Heads-up

- This is coursework, written to learn. Some programs are unfinished and a few don't compile.
- Some labs are insecure on purpose, to show the attack: `PHP/lab7/4sql_inj.php` is open to SQL injection and the login labs handle passwords in plain text. Don't put any of it on a public server.
- The lab manuals and class notes belong to the college and their authors.
- The images in `Image Processing/ip2/DIP_IMAGES` come from the website of Gonzalez and Woods, *Digital Image Processing*, 3rd edition.
