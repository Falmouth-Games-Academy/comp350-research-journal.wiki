Arrays of Structures vs Structures of Array

Wikipedia page - https://en.wikipedia.org/wiki/AOS_and_SOA

Here is an example of the two structures in C++

```c++
struct Point {
	int x;
	int y;
};

/* Array of structures approach */
//Each struct contains information about an individual ball.
struct Ball {
	Point position;
	Point velocity;
	std::string name;
};

std::vector<Ball> balls;

//Updating is as simple as looping over the array of balls.
void update_positions(std::vector<Ball>& bs) {
	for(auto& b : bs) {
		b.position.x += b.velocity.x;
		b.position.y += b.velocity.y;
	}
}

//If we only care about a particular attribute (in this case, the name) we
//have to load the entire ball into the function, which would be wasteful.
void print_names(const Balls& bs) {
	for(auto& b : bs) {
		std::cout << b.name << '\n';
	}
}

/* Structure of arrays approach */
//The struct consists of arrays of each particular attribute of the ball.
struct Balls {
	int n_balls;
	std::vector<Point> positions;
	std::vector<Point> velocities;
	std::vector<std::string> names;
};

//To iterate over the structure of arrays, we have to iterate over each of the 
//relevant arrays.
void update_positions(Balls& bs) {
	for(int i = 0; i < bs.n_balls; ++i) {
		//Retrieve the information of the ball at this index
		auto *c_position = &bs.positions[i];
		auto *c_velocity = &bs.velocities[i];
		//Do stuff with it
		c_position->x += c_velocity->x;
		c_position->y += c_velocity->y;
	}
};

//If we only care about a particular attribute, we only have to load the 
//relevant arrays, and nothing else.
void print_names(const Balls& bs) {
	for(int i = 0; i < bs.n_balls; ++i) {
		auto *c_name = bs.names[i];
		std::cout << *c_name << '\n';
	}
}
```


## Whats the difference
The main difference between the two methods of storing variables is how they look in memory. As explained [here](https://www.gamedev.net/forums/topic/666587-array-of-structs-vs-struct-of-arrays-and-cache-friendliness/) an array of sructs will store the objects of the structs in sequence say you have a struct containing 3 floats a,b,c an array of structs will likely store them like so : a,b,c,a,b,c,a,b,c,a,b,c... whereas a struct of arrays will store the floats next to each other: a,a,a,a,a...,b,b,b,b,b...,c,c,c,c,c...

## When should I use one over the other
To make use of Streaming SIMD Extensions (SSE) the instruction performed on one piece of data has to be the same as the others, possibly on the same type of object. This pushes me to conclude that in circumstances where you need to perform batch calculation on all the objects individually that structures of arrays are more effective as the object type is more likely to receive the same calculation. However if you are storing the floats to be computed together such as computing vectors, having the three floats next to each other has a possibility in improving memory reads as you are reading three values in a sequence rather than jumping long distances to read the three individual numbers making arrays of structs more effective.

In short on x86 based systems for computing values independantly use Structures of Arrays, for calculating the numbers together use Arrays of Structures.

## What is  SSE
Streaming SIMD Extensions (SSE) ([SIMD](https://en.wikipedia.org/wiki/SIMD) stands for Single Instruction, Multiple Data) and was an extension to the x86 instruction set introduced by intel in 1999, SSE is an additional set of instructions that can be used to process 4 32-bit numbers in one cycle or 2 64-bit numbers with SIMD. In order for SSE to be effective it's access to memory needs to quick and responsive to keep up with the data it's processing. It's use can make the manipulation of an array of floats up to 3 times faster without other hardware advantages made available with the use of the SSE instruction set such as hardware square root calculations.

![SIMD Diagram](http://cdn.arstechnica.net/cpu/2q00/ps2/figure10.gif)

## Structs Vs Classes
I first looked into how a struct differed from a class when I was looking into this problem. Turns out that there is only one functional difference and that is if the objects are private or public by default. The mixed use of classes and structs is purely for personal reasons and readability.