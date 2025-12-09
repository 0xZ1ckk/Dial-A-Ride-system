Università degli Studi di Milano

Dipartimento di Informatica

Course "Simulation" - Exam Project, A.Y. 2025/2026

Student: Omar Pasculli

Project Title: Dial-A-Ride system

**Introduction:**

The project models a Dial-a-Ride (DAR) system. These kind of systems
represent a class of demand-responsive transportation services in which
passengers request transportation between arbitrary points within a
service region.

Clients and vehicles are generated randomly, based on probability
distributions. Every client books a ride and waits for a car to pass by.
The vehicle then picks up the client and brings it to its destination.
Once the client gets dropped off, the vehicle goes back to wait for the
next client.

The goal is to investigate how different system configurations---vehicle
availability, request arrival patterns---affect service performance,
scalability, and customer satisfaction.

**Model:**

The system is simulated using a discrete events paradigm. Inside the
system there's a collection of nodes that represent areas where clients
can spawn and areas that clients would want to reach. All of these nodes
are connected through paths that allow cars to move from one area to the
other. Vehicles spawn in a dedicated area called *vehicle depot* at the
start of the simulation. At the same time clients get generated in
random places on the map. Each client has a random origin location and a
random destination location that he wants to reach. As soon as he gets
created, he generates a ride request that gets added to a queue.
Vehicles wait in the depot until there's new requests available. At this
point they drive to the client location, pick him up, bring him to his
destination and drop him off. Then they wait there on the spot until a
new ride request is available. The service is supposed to last 17 hours,
ideally from 09:00 A.M. to 00:00 A.M. Unfortunately though, the free
version of Anylogic allows to use the pedestrian library during
simulations only for up to 5 hours. So that will be the actual duration
of each run.

The clients arrival is modeled through a Poisson process. This process
was chosen because it naturally models random and independent arrival
events. Through the rate parameter λ we can easily control in average
how many clients join the system per time unit. The vehicles spawn at a
rate of one per second, not going over a maximum number. Thus we have a
fixed quantity of cars added during the first few seconds of the
simulation. All origin locations and destination locations are assumed
to be equally likely to be selected, thus the distribution used in this
case is a uniform distribution. For traffic simulation, since travel
times are always positive and right-skewed, a triangular distribution is
used, skewed to the right. Every client and every vehicle has an id
which is generated using a uniform distribution.

**Implementation:**

There are two types of nodes: *area* nodes that represent the places
where clients can spawn and where clients want to go. They follow the
format *areaX*, where X is the area number, going from 1 to 51. Then
there's the special node called *vehicleDepotb* where vehicles spawn at
the start of the simulation.

The model uses tree types of agents:

\- *Vehicle*, that represents the car carrying pedestrians around

\- *Client*, that represents the pedestrian that needs to reach its
location

\- *RideRequest*, that represents the booking of a ride

The Vehicle class has a *chosenRequest* field that contains the ride
request that it's servicing at the moment. It also has an *id* field
which is an integer used to identify that particular instance of the
class. This field is initialized on startup using the *uniform_discr()*
function. Another field is *totalServiceTime,* which contains the sum of
all the time intervals that each vehicle spends moving the client
around. These are calculated thanks to two *timeMeasure* blocks.

The Client class has an *id* field and a *creationTime* field that
contains the time in which the client was instantiated. There is also a
*bookingCreationTime* field that contains the time in which the client
booked a ride. This field is used to check how long is the client been
waiting for after adding his *rideRequest* object. This time is set into
the *waitingTime* field. There's also an *origin* and a *destination*
field initialized on the class startup. They contain respectively the
name of the areas where the pedestrian was created and where he wants to
go. The area number is generated through the *uniform_discr()* function,
that picks a random number between 1 and a maximum value, which here is
set to 51.

The *rideRequest* class has origin and destination field that contain
the same values as those same field in the Client object that created
the request. It also contains an id to identify the instance.

The main class has a *nodesList* field that contains the list of all the
area nodes present inside the network. This list is initialized on
startup using reflection and then it's used inside the blocks *Node*
code to give them a position inside the network.

![](vertopal_d4feecab388f4135af20818878205c74/media/image1.png){width="4.752777777777778in"
height="2.2506944444444446in"}

In those cases there's a function that iterates over the list to find
the *INode* object with the same name as the origin or the destination
field of the *rideRequest* object being served. Another field is
*bookingsList* which contains the list of all the bookings created by
the clients that still need to be serviced. *ClientsList* contains the
list of all the clients generated so far. Then there's *vehiclesNumber*
that contains the number of vehicles generated, *workingVehicles* that
contains the list of all the vehicles generated, *totalSimulationTime*
which contains the total duration of the simulation and
*pedestrianInterarrivalRate* that contains the rate at which pedestrians
get generated.

![](vertopal_d4feecab388f4135af20818878205c74/media/image3.png){width="6.6930555555555555in"
height="2.5569444444444445in"}

There are two parallel sequences of blocks, one modeling the behavior of
vehicles and one modeling the behavior of pedestrians. The first
sequence starts with a source block that generates vehicles. On exit
each vehicle is added to the *workingVehicles* list. They get then
inserted into a queue block in which they wait until a *rideRequest*
object is available. The waiting mechanism is achieved though a hold
block, initially locked, that gets unlocked manually through the
*unblock()* function when a pedestrian exits the *bookRide* block. After
passing the hold block the agent goes through a delay block that
simulates the time needed to actually choose the booking to service.
Upon entering it, the vehicle object's field *chosenRequest* is set to
the first *rideRequest* found in the bookings list. The next block is a
*moveTo* block that actually moves the vehicle to the client origin
position. Then there's a queue object that allows the vehicle to wait
there until a pedestrian is ready to be picked up. The following
*pickUp* block inserts the pedestrian inside the container vehicle and
its set to wait for just one client to get in. On pickup the client
waiting time is calculated and stored into his *waitingTime* field. Then
there's another *moveTo* block that moves the container with the
pedestrian inside all the way to the destination node. Following there's
another queue block since the *dropOff* block only allows one input.
After the client gets dropped off, the vehicles goes back to the initial
queue and waits for the creation of another *rideRequest* object to
serve. There's also a pair of *timeMeasure* blocks used to get the time
that each vehicle agent spends carrying to client from origin to
destination.

The pedestrian sequence starts with a *pedestrianSource* block that
generates pedestrians. On exiting this block they get added to the
*waitingClients* list. The following block is a *pedWait* block used to
simulate the action of creating a ride request, performed by the client.
Upon entering this block a *rideRequest* object gets created,
initialized and added to the *bookingsList* list. Also the
*bookingCreationTime* is initialized with the current time. When exiting
this block the *checkNewBooking* hold is unlocked through the unblock()
function. Following there's a *pedExit* block that simulates the
entering of the pedestrian inside the vehicle. Since the *pickupClient*
block accepts only one client on its *pickUp* port, there's a queue
connected to it where pedestrians wait for a car. The sequence continues
after the *dropOff* block with a *getOffVehicle* block followed by a
sink block that represents the client finally reaching his destination.

After each simulation a csv file is written containing some system's
statistics like total number of generated clients, total number of
vehicles used, average client waiting time and etc ...

![](vertopal_d4feecab388f4135af20818878205c74/media/image4.png){width="6.6930555555555555in"
height="4.197916666666667in"}

**Key System Parameters (KSP) and Key Performance Indicators (KPI):**

The key system parameters that are going to affect the behavior of the
model are:

\- Client arrival rate. This is directly correlated to the generation of
new booking requests and directly controls the system load. Higher
arrival rates increase queue pressure and waiting times, potentially
pushing the model into congestion. Lower rates produce under utilization
of resources.

\- Vehicles number. The quantity of vehicles determines the system's
service capacity. With more vehicles, client waiting times decrease and
cancellations decline, but at the cost of lower utilization. Fewer
vehicles improve utilization but risk generating long queues and unmet
demand.

\- Vehicle speed. Since pickup and drop-off operations require vehicles
to physically move between nodes, the assigned speed strongly influences
how long a vehicle remains busy. Longer travel times reduce the system's
ability to serve requests and amplify congestion effects.

The key performance indicators are:

\- Average waiting time to pickup. This measures client experience
directly, quantifying how long users wait before boarding a vehicle.

\- Vehicle time utilization. The fraction of time each vehicle spends in
productive service versus idle state indicates the efficiency of the
fleet. Balanced utilization is a sign of well-matched demand and
capacity.

\- Throughput (completed trips per time unit). This reflects the
operational productivity of the system

\- Service efficiency. It tells how many trips have been completed and
describes how well the system performs overall

**Experimental analysis:**

In the first experiment we analyze how client arrival and vehicles
generation affect:

\- average waiting time of clients

\- vehicle time utilization

\- service efficiency

\- throughput

We consider tree possible arrival rates for clients, which are 200
agents per hour (high), 100 agents per hour (medium) and 50 agents per
hour (low). Vehicle speed is fixed. To reach client origin position, the
minimum time is 10 minutes, the maximum is 30 minutes and the mode is 20
minutes. To reach client destination, the minimum time is 20 minutes,
the maximum time is 60 minutes and the mode is 30 minutes. For vehicles
we input either 20 vehicles (low) or 50 vehicles (high).

+-------+------------+----------------+----------------+--------------+
|       | Avg client | Vehicle time   | Service        | Throughput   |
|       | waiting    | utilization    | efficiency     |              |
|       | time       |                |                |              |
+-------+------------+----------------+----------------+--------------+
| Low   | 2 hours    | 91%            | 14%            | 29           |
| vehi  | and 2      |                |                | clients/hour |
| cles, | minutes    |                |                |              |
| high  |            |                |                |              |
| peds  |            |                |                |              |
+-------+------------+----------------+----------------+--------------+
| Low   | 1 hour and | 90%            | 29%            | 29.8         |
| vehi  | 39 minutes |                |                | clients/hour |
| cles, |            |                |                |              |
|       |            |                |                |              |
| m     |            |                |                |              |
| edium |            |                |                |              |
| peds  |            |                |                |              |
+-------+------------+----------------+----------------+--------------+
| Low   | 47 minutes | 86%            | 58%            | 28.2         |
| vehi  |            |                |                | clients/hour |
| cles, |            |                |                |              |
| low   |            |                |                |              |
| peds  |            |                |                |              |
+-------+------------+----------------+----------------+--------------+

+-------+-----------+----------------+-----------------+-------------+
|       | Avg       | Vehicle time   | Service         | Throughput  |
|       | client    | utilization    | efficiency      |             |
|       | waiting   |                |                 |             |
|       | time      |                |                 |             |
+=======+===========+================+=================+=============+
| High  | 1 hours   | 90%            | 36%             | 76.2        |
| vehi  | and 28    |                |                 | c           |
| cles, | minutes   |                |                 | lients/hour |
|       |           |                |                 |             |
| high  |           |                |                 |             |
| peds  |           |                |                 |             |
+-------+-----------+----------------+-----------------+-------------+
| High  | 19        | 85%            | 74%             | 74          |
| vehi  | minutes   |                |                 | c           |
| cles, |           |                |                 | lients/hour |
|       |           |                |                 |             |
| m     |           |                |                 |             |
| edium |           |                |                 |             |
| peds  |           |                |                 |             |
+-------+-----------+----------------+-----------------+-------------+
| High  | 18        | 53%            | 90%             | 44.2        |
| vehi  | seconds   |                |                 | c           |
| cles, |           |                |                 | lients/hour |
|       |           |                |                 |             |
| low   |           |                |                 |             |
| peds  |           |                |                 |             |
+-------+-----------+----------------+-----------------+-------------+

The results of the six simulation runs clearly show how the interaction
between the number of vehicles generated and client arrival rate defines
the overall performance of the system. When the number of vehicles is
low, the system rapidly becomes congested as demand increases. Under
high pedestrian arrival rates with a small fleet, average waiting times
grow dramatically, up to more than two hours, while vehicle utilization
is over 90%. This indicates a severely overloaded scenario in which
vehicles are constantly busy but still unable to satisfy most requests,
as reflected by the very low service efficiency (14--29%) and limited
throughput (around 29 clients/hour). As demand decreases, the system
becomes more balanced: with low pedestrian arrivals and still a small
fleet, waiting times drop to 47 minutes, vehicle utilization decreases
slightly, and service efficiency improves to 58%, although throughput
remains constrained by the limited number of vehicles. With a larger
fleet, the system becomes more resilient, showing significantly improved
performance across most KPIs. Even under high demand, the increased
number of vehicles reduces waiting times to 1 hour and 28 minutes and
substantially increases service efficiency to 36%. Under medium demand,
the benefits of additional vehicles become even more evident: waiting
times fall to 19 minutes, service efficiency reaches 74%, and throughput
increases to 74 clients/hour, demonstrating that the system is no longer
capacity-limited. Finally, with high fleet size and low demand, the
system operates in an uncongested and efficient way, with extremely low
waiting times (18 seconds), high service efficiency (90%), and reduced
vehicle utilization (53%), reflecting a surplus of available capacity.

In the second experiment we keep the medium pedestrian / high fleet
input configuration and we try to vary vehicle speed, specifically in
the block where vehicles bring client to their destination. We'll use 3
different speed configurations: high speed level with minimum 10
minutes, maximum 30 minutes and mode 15 minutes, medium speed level with
minimum 20, maximum 60 and mode 30 minutes, low speed level with minimum
60, maximum 120 minutes, mode 80 minutes.

  ----------------- ----------------- ----------------- -----------------
                    Avg client        Vehicle time      Throughput
                    waiting time      utilization       

  High speed        18 seconds        58%               95.2 clients/hour

  Medium speed      19 minutes        85%               71.6 clients/hour

  Low speed         1 hour and 30     83%               29.2 clients/hour
                    minutes                             
  ----------------- ----------------- ----------------- -----------------

At high speed, vehicles complete trips quickly, which dramatically
reduces the average waiting time to just 18 seconds and allows the
system to handle a much higher number of clients, achieving the highest
throughput of 95.2 clients per hour. Vehicle utilization in this
scenario is moderate (58%), indicating that the fleet is sufficiently
large to absorb demand even when vehicles become available very
frequently. When speed is reduced to a medium level, performance changes
significantly: average waiting time rises to 19 minutes and throughput
drops to 71.6 clients per hour, while vehicle utilization increases to
85%. This shows that slower travel directly increases the time each
vehicle spends servicing a request, reducing system capacity and pushing
the fleet closer to saturation. Under low-speed conditions, these
effects become more obvious. Waiting times exceed 1 hour and 30 minutes,
throughput falls to 29.2 clients per hour, and utilization remains high
at 83%, indicating that vehicles are constantly busy but unable to meet
demand due to prolonged travel times. Overall, these results demonstrate
that vehicle speed is a critical factor in determining service quality
and throughput: faster vehicles reduce service times, increase
availability, and enable the system to operate efficiently, whereas
slower speeds create bottlenecks that propagate through the system,
leading to long queues, high waiting times, and a general degradation in
performance even when the fleet size is large.

**Conclusions:**

The set of simulation experiments highlights the strong interdependence
between fleet capacity, client arrival rates, and vehicle speed in
determining the performance of the system. Across all scenarios, the
results consistently show that fleet size is the dominant factor
controlling system stability and service quality. The experiments on
vehicle speed further underline the importance of operational
conditions. Faster travel speeds significantly enhance performance by
reducing service times, increasing vehicle availability, and enabling
the system to reach high throughput levels. Conversely, slower speeds
create bottlenecks regardless of fleet size, leading to long waiting
times and reduced throughput even when vehicles are abundant. Finally,
the combined experiments indicate that the best-performing
configurations are those that pair a sufficiently large fleet with
moderate or high demand and reasonably high vehicle speeds. Under these
conditions, the system maintains low waiting times, high throughput, and
robust service efficiency while avoiding excessive vehicle idleness.
