# Super Deliveries
Super Deliveries comes in two versions, one with an API and one for running exclusively in the terminal. This wiki page is for the version running solely in the terminal, and therefore it comes with a GUI.


![SP beginning](https://user-images.githubusercontent.com/99674687/201478450-b7041761-da14-4a33-91f2-3cbd205cda4e.png)

The program is pretty straightforward: At launch it connects to a database and loads all orders there, and each order gets a randomized delivery address.

The user can then define if there is a limiting factor, such as weight, for todays deliveries. If it is, the program uses a dynamic knapsack solution with the ability to return not only the total most valuable amount under this weight limit, but the orders where this amount comes from.
This enables us to select these orders and deliver them.

The program calculates the distance it would take to deliver them:
* One by one, going back and forth to the office
* Sorted after distance from the office
* Sorted after direction
* And finally using the program's own logic and the A* search algorithm. The logic is summarized after the final route is displayed, as can be seen at the end of this page.

The distances are compared and if Super Deliveries was the fastest, it increments a counter on a History table in the database, so for each run you can see how many times Super Deliveries was the best method of the total number of runs.
Usually (in about 90% of the time) it is, and if it gets beaten it is very close to the sorted after direction method.

The map is generated from a list of data of addresses in New York City, available in the database. A graph is created, which A* use.

The two-dimensional map displayed below is generated from the graph as well. Each address in an object, and holds information such as if an order is delivered to here, and if the program visited this address on its path to deliver all objects.

![SP final](https://user-images.githubusercontent.com/99674687/201478646-99ad7c86-9d85-4f3a-aa08-1b943c88dca2.png)
