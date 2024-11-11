---

### **Test Case 1: Basic Functionality with Minimal Graph**

- **Objective**: Verify basic functionality with a single edge between two locations, forming the simplest possible MST.
- **Description**: The system should identify the route as the MST since there is only one edge and two locations.

#### **Input**
```
Enter the number of locations (vertices): 2
Enter the number of routes (edges) between locations: 1

Enter routes and their respective passenger volumes (demand):
Route 1 - Start Location (ID): 0
Route 1 - End Location (ID): 1
Route 1 - Passenger Volume (demand): 10
```

#### **Expected Output**
```
Optimal Routes (based on current demand):
Route from 0 to 1 with demand: 10
```

![output](https://github.com/This-is-maahi/optifleet/blob/main/Images/Test%20case%201.png)

---

### **Test Case 2: Single Node with No Routes**

- **Objective**: Validate system behavior with a graph containing a single location and no routes.
- **Description**: With only one node and no edges, the system should recognize no MST can be formed.

#### **Input**
```
Enter the number of locations (vertices): 1
Enter the number of routes (edges) between locations: 0
```

#### **Expected Output**
```
Optimal Routes (based on current demand):
(No routes available)
```

![output](https://github.com/This-is-maahi/optifleet/blob/main/Images/Test%20case%202.png)


---

### **Test Case 3: Identical Demand Across Multiple Routes**

- **Objective**: Confirm that the algorithm correctly handles cases where all routes have identical demand.
- **Description**: Four locations with multiple edges of equal weight should yield a correct MST without introducing cycles.

#### **Input**
```
Enter the number of locations (vertices): 4
Enter the number of routes (edges) between locations: 6

Enter routes and their respective passenger volumes (demand):
Route 1 - Start Location (ID): 0
Route 1 - End Location (ID): 1
Route 1 - Passenger Volume (demand): 10

Route 2 - Start Location (ID): 0
Route 2 - End Location (ID): 2
Route 2 - Passenger Volume (demand): 10

Route 3 - Start Location (ID): 0
Route 3 - End Location (ID): 3
Route 3 - Passenger Volume (demand): 10

Route 4 - Start Location (ID): 1
Route 4 - End Location (ID): 2
Route 4 - Passenger Volume (demand): 10

Route 5 - Start Location (ID): 1
Route 5 - End Location (ID): 3
Route 5 - Passenger Volume (demand): 10

Route 6 - Start Location (ID): 2
Route 6 - End Location (ID): 3
Route 6 - Passenger Volume (demand): 10
```

#### **Expected Output**
```
Optimal Routes (based on current demand):
Route from 0 to 1 with demand: 10
Route from 0 to 2 with demand: 10
Route from 0 to 3 with demand: 10
```

![output](https://github.com/This-is-maahi/optifleet/blob/main/Images/Test%20case%203.png)

---

### **Test Case 4: Disconnected Graph**

- **Objective**: Assess system behavior when the graph is disconnected, with certain locations isolated.
- **Description**: The system should identify that an MST is not feasible due to disconnected components.

#### **Input**
```
Enter the number of locations (vertices): 5
Enter the number of routes (edges) between locations: 2

Enter routes and their respective passenger volumes (demand):
Route 1 - Start Location (ID): 0
Route 1 - End Location (ID): 1
Route 1 - Passenger Volume (demand): 5

Route 2 - Start Location (ID): 2
Route 2 - End Location (ID): 3
Route 2 - Passenger Volume (demand): 10
```

#### **Expected Output**
```
Optimal Routes (based on current demand):
(Graph is disconnected, no complete MST)
```

![output](https://github.com/This-is-maahi/optifleet/blob/main/Images/Test%20case%204.png)


---

### **Test Case 5: Cycle Detection and Resolution**

- **Objective**: Ensure the system correctly excludes cycles in constructing the MST.
- **Description**: A cyclic graph should yield an MST without including any redundant edges that would form a loop.

#### **Input**
```
Enter the number of locations (vertices): 5
Enter the number of routes (edges) between locations: 7

Enter routes and their respective passenger volumes (demand):
Route 1 - Start Location (ID): 0
Route 1 - End Location (ID): 1
Route 1 - Passenger Volume (demand): 10

Route 2 - Start Location (ID): 1
Route 2 - End Location (ID): 2
Route 2 - Passenger Volume (demand): 15

Route 3 - Start Location (ID): 2
Route 3 - End Location (ID): 3
Route 3 - Passenger Volume (demand): 20

Route 4 - Start Location (ID): 3
Route 4 - End Location (ID): 4
Route 4 - Passenger Volume (demand): 25

Route 5 - Start Location (ID): 4
Route 5 - End Location (ID): 0
Route 5 - Passenger Volume (demand): 30

Route 6 - Start Location (ID): 1
Route 6 - End Location (ID): 3
Route 6 - Passenger Volume (demand): 12

Route 7 - Start Location (ID): 0
Route 7 - End Location (ID): 2
Route 7 - Passenger Volume (demand): 5
```

#### **Expected Output**
```
Optimal Routes (based on current demand):
Route from 0 to 2 with demand: 5
Route from 0 to 1 with demand: 10
Route from 1 to 3 with demand: 12
Route from 3 to 4 with demand: 25
```
![output](https://github.com/This-is-maahi/optifleet/blob/main/Images/Test%20case%205.png)

---

### **Test Case 6: Zero Demand Values**

- **Objective**: Test if the system correctly processes edges with zero demand values.
- **Description**: Zero-weight edges should be allowed, with MST incorporating them based on connectivity and minimal demand.

#### **Input**
```
Enter the number of locations (vertices): 3
Enter the number of routes (edges) between locations: 3

Enter routes and their respective passenger volumes (demand):
Route 1 - Start Location (ID): 0
Route 1 - End Location (ID): 1
Route 1 - Passenger Volume (demand): 0

Route 2 - Start Location (ID): 1
Route 2 - End Location (ID): 2
Route 2 - Passenger Volume (demand): 5

Route 3 - Start Location (ID): 0
Route 3 - End Location (ID): 2
Route 3 - Passenger Volume (demand): 10
```

#### **Expected Output**
```
Optimal Routes (based on current demand):
Route from 0 to 1 with demand: 0
Route from 1 to 2 with demand: 5
```
![output](https://github.com/This-is-maahi/optifleet/blob/main/Images/Test%20case%206.png)

---
