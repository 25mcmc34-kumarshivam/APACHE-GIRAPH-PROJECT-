# Graph Burning Presentation Guide

This guide follows the current 21-slide presentation in the same order. The **Hinglish section** is for Kumar and Archana to understand and practise. The **English section** is a suggested way to explain the slide to the panel. Do not read every word from the slide; use the slide as a visual aid and explain the idea naturally.

## First: the one-minute project story

### Hinglish samajh

Hamare project ka main goal hai Graph Burning Problem ke liye distributed algorithm banana. Graph mein vertices aur edges hote hain. Kuch selected vertices alag-alag rounds mein fire start karte hain aur fire graph ke edges ke through spread hoti hai. Har vertex ke output mein hum batate hain ki woh burn hua ya nahi, aur agar burn hua to pehli baar kis round mein burn hua.

Humne Apache Giraph ko Hadoop, HDFS aur YARN ke saath use kiya. Pehle chhote examples se Giraph ka input, vertex, message aur superstep samjha. Phir Java mein Graph Burning computation banaya. Python ka independent checker banaya, taaki Giraph ke output ko pehle se calculate kiye gaye expected result se compare kar sakein. Small graph se lekar Web-Google ke 348,087-vertex experiment tak same workflow test hua.

### English version

Our project implements a distributed algorithm for the Graph Burning Problem. Selected vertices start the fire in different rounds, and fire spreads through graph edges. For every vertex, we report whether it burned and the first round in which it burned. We use Apache Giraph with Hadoop, HDFS and YARN. We first learned the framework through standard graph programs, then implemented Graph Burning in Java and independently checked the result with Python. The workflow was tested from small teaching graphs to a 348,087-vertex Web-Google experiment.

---

## Slide 1 — Title page

### What is on the slide

The project title is **Implementation of Distributed Algorithm for Graph Burning Problem**. It also gives the SCIS / University of Hyderabad context and both student names and roll numbers.

### Hinglish explanation

Yeh opening slide hai, isliye yahan sirf project identity clear karni hai. Title se panel ko turant pata chalta hai ki problem Graph Burning hai aur implementation distributed algorithm ke form mein hai. “Distributed” ka matlab hai ki graph computation ko vertex-level work aur messages mein organise kiya gaya hai. Hamein yahan yeh claim nahi karna ki humne multi-machine cluster complete kar diya hai. Hamara current measured setup ek lab machine par Hadoop/YARN pseudo-distributed setup tha, lekin program Giraph ke distributed vertex-centric model ke liye likha gaya hai.

### English speaking notes

“Good morning. Our project is titled *Implementation of Distributed Algorithm for Graph Burning Problem*. We are Kumar Shivam and Archana Kumari from SCIS, University of Hyderabad. This work focuses on implementing the Graph Burning computation using Apache Giraph and verifying its output independently.”

### Relation to the project

Every later slide explains one part of this title: the aim, the problem, the platform, the implementation, the experiments and the next research step.

---

## Slide 2 — Aim of the project

### What is on the slide

The overall aim is to develop a distributed algorithm that can run on large-scale datasets, from million-vertex graphs to billion-scale graphs where infrastructure permits. It has two parts: implement Graph Burning, and later find an optimal or near-optimal burning sequence.

### Hinglish explanation

Is slide mein do alag goals ko clearly separate kiya gaya hai. Pehla goal implementation hai: user graph aur burning sequence de, Giraph calculation kare, aur har vertex ka burn round de. Doosra goal research part hai: kaunsi sequence fire ko efficiently spread karegi, usko find karna. Is semester mein pehla goal ka working baseline complete hua. Sequence abhi supplied / reproducible sequence hai; hum usko optimal claim nahi kar rahe. Optimal sequence ka method next phase ka kaam hai.

Million aur billion scale ka matlab target capability hai, na ki yeh claim ki humne billion vertices ka experiment complete kar liya. Panel pooche to clearly bolna: “We have validated the workflow on 348,087 vertices; larger-scale execution is planned according to available resources.”

### English speaking notes

“Our aim has two parts. First, we implement the Graph Burning process and verify the burn round of every vertex. Second, we will propose a distributed method to identify an optimal or near-optimal sequence of source vertices. This semester establishes the correct input-driven baseline; sequence optimisation is future work.”

---

## Slide 3 — Progress throughout the semester

### What is on the slide

The slide lists the actual progression: SSH connection, HDFS/YARN startup, Maven build, learning programs, input/output design, Java implementation, Python tools and tests on 9-, 30-, 120- and 348,087-vertex graphs.

### Hinglish explanation

Yeh slide hamare six-month work ka roadmap hai. Pehle lab computer se SSH ke through connect hona seekha. Hadoop services `hduser` account se chalti hain, aur Giraph source/build work `mca2025` account se hota hai. HDFS data store karta hai aur YARN job run karta hai. Maven se Giraph examples JAR banaya. Direct Graph Burning par jump nahi kiya; pehle PageRank, degree, BFS aur shortest path se framework samjha. Uske baad input format, custom reader, Java computation, Python preview aur comparison scripts banaye.

### English speaking notes

“We followed a staged development path. We first made the lab setup reliable, then built Giraph, learned the framework through standard algorithms, defined our input and output format, implemented Graph Burning, and finally verified it on progressively larger graphs.”

### Likely question

**Why did you run PageRank, BFS and degree first?** They helped us learn Giraph’s common structure: vertex values, edges, messages, supersteps, HDFS input and YARN output before writing our own computation.

---

## Slide 4 — Problem definition

### What is on the slide

It defines vertices, edges, burning sequence, round-wise spreading and the `NB` state. It also states that the sequence is supplied by the user in the current scope.

### Hinglish explanation

Graph ko vertices aur edges se represent karte hain. Burning sequence mein har round ke liye ek source vertex diya jata hai. Round 1 mein first source ignite hota hai. Agle round mein next source ignite hota hai aur previous burned set se fire ek edge aage spread hoti hai. Vertex ko pehli baar jis round mein fire milti hai wahi uska answer hai. Agar fire kabhi nahi pahunchi to `NB` aur `-1` likhte hain.

Important: current program user-supplied sequence ko execute karta hai. Yeh sequence search ya optimise nahi karta. Is distinction ko hamesha clear rakho.

### English speaking notes

“The input graph and the source sequence are given to the program. In each round, the next source ignites and the fire advances one edge from the previous newly burned frontier. Each vertex is recorded only at its first burn round. Vertices that are never reached are marked NB with round -1.”

---

## Slide 5 — Distributed technology used

### What is on the slide

Apache Hadoop provides the platform, HDFS stores data, YARN manages execution, Giraph runs the vertex computation, Java/Maven build the code, and Python prepares and checks results.

### Hinglish explanation

Har tool ka alag role hai. HDFS ko distributed file system samjho: input aur output logical directories mein rakhte hain. YARN ResourceManager aur NodeManager ke through job ke containers manage karta hai. Giraph actual graph algorithm run karta hai. Java mein vertex rule likha gaya aur Maven ne source ko compile karke JAR banaya. Python Giraph ka replacement nahi hai; Python independent expected result aur validation ke liye hai.

Single-machine clarification important hai: services ek lab PC par pseudo-distributed mode mein run hue. Architecture distributed hai, lekin multi-worker performance experiment abhi future work hai.

### English speaking notes

“HDFS handles graph storage, YARN manages job execution, and Giraph runs the vertex-centric algorithm. Java contains the computation, Maven packages it, and Python independently predicts and checks the result. Our current measurements use a single-machine Hadoop/YARN laboratory setup; multi-worker execution is planned next.”

---

## Slide 6 — Software installed and used

### What is on the slide

Ubuntu 22.04, OpenJDK 8, Hadoop 2.7.7, Apache Giraph 1.4.0-SNAPSHOT, Maven, Python 3, Git and SSH are listed with their purposes.

### Hinglish explanation

Yeh software list reproducibility ke liye hai. Ubuntu operating system hai. Java 8 Hadoop aur Giraph ke compatible runtime ke liye use hua. Hadoop mein HDFS aur YARN components hain. Giraph source ko Maven se build kiya. Python scripts input validate, expected output calculate, round files aur images banate hain. Git source aur documentation history ke liye, SSH lab machine access ke liye use hua.

### English speaking notes

“This slide records the software environment needed to reproduce the work. Java and Maven build the Giraph program; Hadoop supplies HDFS and YARN; Python checks the result; Git stores the project; and SSH gives us access to the shared laboratory machine.”

---

## Slide 7 — Apache Giraph

### What is on the slide

Giraph is an iterative graph-processing framework. A graph is divided into vertices, values and outgoing edges. The programmer writes the rule for one vertex, and Giraph applies that rule to every vertex in repeated supersteps.

### Hinglish explanation

“Programmer writes the rule for one vertex” ka meaning hai ki hamein har vertex ke liye separate code nahi likhna. Hum `compute()` method mein ek vertex ka behaviour define karte hain. Giraph same method ko graph ke sabhi vertices par chalata hai. Vertex apni value aur incoming messages padhta hai, update karta hai aur neighbours ko messages bhejta hai. Superstep ek synchronized computation round hai.

### English speaking notes

“Giraph uses a vertex-centric model. We write the computation rule once for one vertex. Giraph executes that rule for all vertices in repeated supersteps. Vertices communicate through messages to their neighbouring vertices.”

---

## Slide 8 — How Giraph works: vertex-centric model

### What is on the slide

The five stages are Load, Compute, Send, Synchronize and Stop. For Graph Burning, the vertex value stores the first burn round and a message carries a possible next round.

### Hinglish explanation

Load mein HDFS se vertex aur neighbours read hote hain. Compute mein vertex current value aur messages dekhta hai. Send mein woh selected neighbours ko next-round information bhejta hai. Synchronize ka matlab sab vertices current superstep finish karte hain, uske baad next start hota hai. Stop tab hota hai jab further work nahi bacha.

Graph Burning mein superstep ko round se relate karte hain. Agar message vertex ko round 3 mein milta hai aur woh pehle burn nahi hua, to uska first burn round 3 store hota hai. Pehle se burned vertex ko later message se overwrite nahi karte.

### English speaking notes

“A Giraph computation loads the graph, computes locally, sends messages, waits at a synchronization barrier, and stops when no further work is needed. In our rule, a vertex stores its first burn round and messages carry the round in which a neighbour may burn.”

---

## Slide 9 — Preliminary programs used for learning

### What is on the slide

PageRank, in-degree, out-degree, BFS and shortest path are listed with what each taught us.

### Hinglish explanation

PageRank se repeated messages aur iterative scores samjhe. In-degree incoming edges count karta hai, out-degree outgoing edges count karta hai. BFS source se edge distance deta hai. Shortest path weighted edges ke saath distance calculate karta hai. In examples se input format, output format, message passing, supersteps aur YARN job execution samajh aaya. Yeh algorithms final Graph Burning algorithm nahi hain; yeh learning foundation the.

### English speaking notes

“These preliminary programs were training exercises. They taught us how Giraph represents vertices and edges, how messages move, how supersteps repeat, and how HDFS/YARN jobs are submitted. That knowledge was then used for our custom Graph Burning computation.”

---

## Slide 10 — Graph Burning rule

### What is on the slide

The burning sequence is source 1, source 2, source 3 and so on. Round 1 burns source 1; later rounds ignite the next source and move fire one edge from the previous burned set. A vertex is recorded once. The sequence is not yet claimed to be optimal.

### Hinglish explanation

Example sequence `3:8:6` mein round 1 ka source 3 hai, round 2 ka source 8, round 3 ka source 6. Round 2 mein source 8 khud burn hota hai aur round 1 mein newly burned frontier se one-edge spread hota hai. Round 3 mein source 6 ignite hota hai aur round 2 ki newly burned frontier spread karti hai. Hamara current baseline sequence input se milta hai. Best sequence find karna alag optimisation problem hai.

### English speaking notes

“The sequence controls when sources ignite, but the sequence itself is not selected by the current program. The program executes the supplied sequence correctly and records first arrival rounds. Optimising that sequence is a separate research stage.”

---

## Slide 11 — Small example: path graph and rounds

### What is on the slide

A nine-vertex path is shown with sequence `3:8:6` and three round images.

### Hinglish explanation

Path graph `1—2—3—4—5—6—7—8—9` hai. Round 1 mein 3 burn hota hai. Round 2 mein source 8 burn hota hai aur 3 se one edge distance wale 2 aur 4 burn hote hain. Round 3 mein source 6 burn hota hai aur previous frontier se next vertices burn hote hain. Images ka purpose hai ki panel ko table ke saath visual state bhi dikhe. Colour burned set ko show karta hai; image ko exact algorithm ka proof nahi, round-wise understanding aid samjho.

### English speaking notes

“We first used a nine-vertex path because it can be checked by hand. The three images show the burned set after rounds 1, 2 and 3. This small example makes the source ignition and one-edge-per-round spreading rule easy to verify before using large data.”

---

## Slide 12 — Raw data to Giraph format conversion

### What is on the slide

The left block shows downloaded raw edge records as `FromNodeId ToNodeId`. The right block shows the adjacency-list format required by our Giraph reader: vertex id, source round and neighbour:weight pairs.

### Hinglish explanation

Internet se downloaded SNAP file Graph Burning input nahi hoti. Usmein sirf edge pairs hote hain, jaise `1 2`, meaning node 1 aur node 2 connected hain. Usmein burning sequence nahi hoti. Python conversion script raw edge pairs read karke adjacency list banata hai. Har vertex ki line mein first field vertex id hai, second field source round hai; `0` ka matlab is vertex ko source nahi banaya. Uske baad `neighbour:weight` pairs hain. Graph Burning yahan weight ko calculation cost ki tarah use nahi karta; `:1` format reader compatibility ke liye hai. Part files ek hi logical graph ke split pieces hain.

### English speaking notes

“The downloaded SNAP data contains only edge pairs; it does not contain a Graph Burning sequence. We convert those records into the adjacency-list format expected by our Giraph input reader. The first field is the vertex id, the second is its scheduled source round, and the remaining fields are neighbour and weight pairs. The converted part files together form one graph.”

### Likely question

**Why not give the raw SNAP file directly to Giraph?** Because our custom reader expects one vertex per record with its complete neighbour list and source-round field. The raw file stores individual edge records, so it must be converted first.

---

## Slide 13 — Code used: run the Giraph job

### What is on the slide

The Bash runner reads the HDFS input, gets the number of scheduled rounds using the Python validator, invokes `hadoop jar` / `GiraphRunner`, selects the custom input format and computation, and writes raw HDFS output.

### Hinglish explanation

Runner script repeatable procedure hai. User input HDFS path aur output HDFS path deta hai. Script pehle schedule validate karta hai aur total rounds nikalta hai. Phir `hadoop jar` se GiraphRunner start hota hai. `-vif` custom vertex input format select karta hai, `-vip` input path deta hai, `-op` output path deta hai, aur `-w 1` current single-worker setup ko represent karta hai. Raw output ko alag path par rakha jata hai, phir formatter readable output banata hai.

### English speaking notes

“This script makes the execution repeatable. It validates the input, calculates the number of rounds, launches Giraph with our custom input format and computation class, and writes the raw result to HDFS. A second step formats that numeric result for reading and comparison.”

---

## Slide 14 — Code used: Graph Burning computation

### What is on the slide

The Java code calculates the current round from the superstep, checks whether a scheduled source is due, records first arrival, and sends the next round to neighbours.

### Hinglish explanation

`getSuperstep() + 1` se current burn round milta hai. Negative stored value source ke scheduled waiting state ko mark karta hai. Jab current round source ke schedule se match karta hai, source ignite hota hai. Agar vertex ko pehli baar fire milti hai to `firstArrival` current round store karta hai. Uske baad vertex ke neighbours ko `currentRound + 1` ka message bheja jata hai. Agar vertex pehle burn ho chuka hai to later arrival uska answer replace nahi karti.

### English speaking notes

“This is the core vertex rule. The superstep gives the current round. A scheduled source waits until its assigned round. The first valid arrival is stored as the vertex’s burn round, and messages to neighbours carry the next round. Since we retain the first arrival, every output row reports the earliest burn round.”

### Likely question

**Why use messages?** Messages are Giraph’s way for one vertex to communicate a possible next-round event to another vertex without sharing the entire graph state centrally.

---

## Slide 15 — Code used: Python expected-output preview

### What is on the slide

The Python code maintains `burned` and `frontier`, adds the current source, spreads one edge from the previous frontier, saves each round and writes `expected.tsv`.

### Hinglish explanation

Python script Giraph ko replace nahi karta. Yeh independent reference implementation hai. `burned` dictionary mein vertex ka first round store hota hai. `frontier` mein sirf previous round mein newly burned vertices hote hain. Current round ka source add hota hai; phir previous frontier ke neighbours reach hote hain. `newly` se already burned vertices hata dete hain. Round state aur expected TSV save hote hain. NetworkX images optional visual checking ke liye banti hain.

### English speaking notes

“The Python preview applies the same rule independently. It keeps the complete burned map and the newly burned frontier. It adds the source for the current round, spreads one edge from the previous frontier, saves the round state, and writes an expected TSV file. This gives us a reference answer before comparing with Giraph.”

---

## Slide 16 — Code used: format and compare results

### What is on the slide

HDFS raw output is passed through `format_burning_output.py`, sorted, saved as `part-00000`, copied locally, and compared with Python’s expected TSV using `diff -u`.

### Hinglish explanation

Giraph ka raw numeric output human-friendly nahi hota. Formatter value ko `B round` ya `NB -1` mein convert karta hai. HDFS se output read karke sorted final TSV banate hain. Python preview ka `expected.tsv` aur Giraph ka `giraph-actual.tsv` line-by-line `diff` se compare hota hai. Exit code 0 ka exact meaning hai ki dono files same hain. Sirf burned count same hona enough nahi; har vertex ki row aur round match honi chahiye.

### English speaking notes

“We format Giraph’s numeric output into the same readable representation as the Python result. Then we compare the complete files line by line. Exit code 0 means every vertex row, burn status and burn round match exactly.”

---

## Slide 17 — Experiments

### What is on the slide

Two images show the burned set for different rounds of the 30-vertex experiment. The same Java program and Python reference were used.

### Hinglish explanation

Yeh slide experiment ka visual evidence hai. 30-node graph par same input-driven Java program run hua aur Python reference se expected round states banaye. Different images different rounds ke burned set ko show karti hain. Isse panel ko samajh aata hai ki algorithm sirf final table nahi de raha; intermediate round state bhi inspect ki ja sakti hai.

### English speaking notes

“We used the same input-driven implementation on a 30-vertex graph. The images show how the burned set changes between rounds. The Python reference creates these visual states, while Giraph produces the final distributed-computation result.”

---

## Slide 18 — Results: large graph experiment

### What is on the slide

The largest completed experiment had 348,087 vertices, 1,128,693 undirected connections and 8 scheduled source rounds. It produced 243,095 burned and 104,992 unburned vertices, with 348,087 rows from both Python and Giraph.

### Hinglish explanation

Yeh scale aur correctness dono show karta hai. Web-Google SNAP edge list ko convert karke 348k-vertex input banaya. Random source schedule reproducible seed se generate hua; yeh optimal sequence nahi hai. 8 source rounds diye gaye. Fire graph ke connected structure ke hisaab se kuch vertices tak pahunchi aur kuch disconnected/unreached vertices `NB` rahe. Total output rows 348,087 hona proof hai ki har input vertex ka output record bana.

### English speaking notes

“The largest completed run used 348,087 vertices and 1,128,693 undirected connections. It used eight scheduled source rounds. The output contained one row per vertex: 243,095 were burned and 104,992 were unburned. The source schedule was a reproducible baseline, not an optimisation result.”

---

## Slide 19 — Verification and runtime

### What is on the slide

Python expected rows and Giraph actual rows are both 348,087; comparison exit code is 0; burned/unburned counts are shown. Python preview took about 20 minutes, while the Giraph run took 54.887 seconds.

### Hinglish explanation

Correctness mein sabse important `exit code 0` hai. Iska matlab expected aur actual file exact match hain. Runtime ko directly compare karte waqt caution chahiye: Python ne har round ke node tables aur edge lists write kiye, images/preview files bhi banaye. Giraph runner ne mainly final output compute aur write kiya. Isliye Python ka 20-minute preview aur Giraph ka 54.887-second job same amount of work measure nahi karte. Panel ko yeh honest limitation batani hai.

### English speaking notes

“The correctness check is exact: both files have 348,087 rows and `diff` returns exit code 0. The timings are not a like-for-like benchmark. Python generated every round’s tables and edge lists, whereas Giraph computed and wrote the final result. Therefore, the timing difference reflects different workloads, not only algorithm speed.”

### Likely question

**Did the 54.887 seconds include Python preview?** No. It is the Giraph execution workflow. Python preview is a separate reference and visualisation workflow.

---

## Slide 20 — Our contribution this semester

### What is on the slide

The contribution list covers setup documentation, Maven build, custom reader and computation, input format with source rounds, Python tools and experiments from small to large graphs.

### Hinglish explanation

Contribution sirf ek Java file nahi hai. Complete reproducible pipeline banaya: machine access, services startup, build, data conversion, HDFS upload, Giraph run, formatter, Python expected output, round images aur exact comparison. Custom input format mein graph edges ke saath source round bhi store kiya. Isse command line par sequence dene ke bajay input file user-driven ban gayi.

### English speaking notes

“Our contribution is the complete reproducible workflow, not only the computation class. We documented the setup, built Giraph, created an input format carrying source rounds, implemented the vertex program, prepared Python checking tools, and demonstrated the workflow on progressively larger graphs.”

---

## Slide 21 — Conclusion and future work

### What is on the slide

The conclusion says the input-driven Giraph program works and matches Python. Future work is to confirm the final rule, compare source-selection methods, and study larger and multi-worker executions.

### Hinglish explanation

Conclusion mein sirf wahi claim karna hai jo evidence se prove hua: supplied sequence ke liye Graph Burning program run hota hai aur Python/Giraph output match karta hai. Optimal source selection abhi complete nahi hai. Next semester pehle guide ke saath burning rule aur neighbour-limit constraint finalise karenge. Phir random baseline, greedy/simple heuristic aur optimisation-based methods compare karenge. Multi-worker test tab karenge jab stable rule aur comparable measurement plan ready ho.

### English speaking notes

“Our current result is a verified input-driven Graph Burning implementation on Giraph. The next research step is source-sequence selection: first establish the exact rule and evaluation measures, then compare baseline, heuristic and optimisation methods. We also plan larger and multi-worker experiments.”

---

# Important definitions to remember

| Term | Simple meaning |
|---|---|
| Vertex | Graph ka node / point |
| Edge | Do vertices ke beech connection |
| Burning sequence | Har round mein ignite hone wale source vertices ka order |
| Round | Fire process ka discrete time step |
| Frontier | Current round mein newly burned vertices |
| Superstep | Giraph ka synchronized computation step |
| Message | Ek vertex se neighbour ko bheji gayi next-round information |
| HDFS | Hadoop ka distributed storage system |
| YARN | Hadoop ka job/resource manager |
| B | Vertex burned |
| NB | Vertex not burned |
| Exit code 0 | Files exact match hui |

# Questions the panel may ask

## Why is the project called distributed if the experiment used one machine?

**Answer:** The algorithm is written in Giraph’s distributed vertex-centric model, where vertices compute and communicate through messages. Our available lab measurement was on a single machine running Hadoop/YARN in pseudo-distributed mode. Multi-worker execution is planned and will be measured separately.

## Is the burning sequence optimal?

**Answer:** No. The current sequence is a supplied or reproducible baseline used to verify the execution pipeline. Finding an optimal or near-optimal sequence is the second aspect of the project and is planned for the next phase.

## Why use Python if Giraph is the main implementation?

**Answer:** Python is an independent reference implementation. It predicts the expected result before or beside the Giraph run. Comparing complete files prevents us from accepting a result based only on a total count.

## Why convert the SNAP dataset?

**Answer:** SNAP files contain edge pairs only. Our Giraph reader expects one adjacency-list record per vertex with a source-round field and neighbour:weight pairs, so a conversion step is required.

## What does `NB -1` mean?

**Answer:** The vertex was present in the graph but was never reached by the supplied burning sequence, so it has no first burn round.

## Why are there weights if this is Graph Burning?

**Answer:** The `neighbour:weight` syntax matches the Giraph text input format. In our current Graph Burning rule, edges represent connections and the `:1` value is not used as a cost. Weighted optimisation is not claimed in this experiment.

## Why is Python slower than Giraph in the slide?

**Answer:** The two measurements include different work. Python generated all round-wise node and edge files for visual checking, while Giraph computed and wrote the final result. It is not a fair end-to-end speed comparison.

## What is the next real research step?

**Answer:** First confirm the exact burning rule and evaluation measures with the guide. Then implement and compare source-selection methods, beginning with reproducible random and simple heuristic baselines before optimisation.

# Presentation order for two speakers

### Kumar

Slides 1–6: title, aim, semester progress, problem definition, technology and software. Explain the setup and the reason for the staged learning programs.

### Archana

Slides 7–12: Giraph model, preliminary programs, burning rule, path example and raw-data conversion. Explain the algorithm in simple steps.

### Kumar

Slides 13–16: runner script, Java computation, Python preview and exact comparison. Focus on how the code pieces connect.

### Archana

Slides 17–21: experiments, large result, verification/runtime, contribution and future work. State the measured facts and limitations honestly.

# Final speaking advice

1. First explain the small path example before discussing 348,087 vertices.
2. Always distinguish **executing a supplied sequence** from **finding an optimal sequence**.
3. Say “single-machine pseudo-distributed measurement” when describing the current lab setup.
4. Use `exit code 0` and the equal row counts as the strongest correctness evidence.
5. Do not call the random sequence optimal.
6. If a panel member asks about multi-node performance, say it is planned after the rule and measurement setup are finalised.
