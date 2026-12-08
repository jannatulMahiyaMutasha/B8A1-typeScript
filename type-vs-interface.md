Type Alias vs Interface in TypeScript
Introduction
TypeScript uses type aliases and interface to define the structure of data. Type aliases and Interface help developers write clean, organized and understandable code. They have some important differences and they look similar.

Detailed Explanation with Code Examples:
1. What is a Type Alias?
A Type alias gives a new name to a type. It can define objects, strings, numbers, unions and intersections.

Example:

type Student = {
  name: string;
  roll: number;
};

const student: Student = {
  name: "Mahiya",
  roll: 1
};
So, here is Student describes an object with a name and roll.

2. What is an Interface?
An interface is mainly used to describe the structure of an object. It defines which properties an object should have.

Example:

interface Student {
  name: string;
  course: string;
}

const student: Student = {
  name: "Mahin",
  course: "CSE"
};
Here, the student object must contain a name and a course.

3. Main Differences
type supports primitive, union, intersection and object types.
interface mainly describes object structures.
A type can combine types using the & operator.
An interface can be extended using extends.
Interfaces support declaration merging but type aliases do not.

When Should i use them?
Use type when working with union, intersection, or different types of data. Use interface when defining object structures, especially for classes and reusable object designs.

Conclusion
Both type and interface are important in TypeScript. They help developers write organized and reusable code. Choosing the right one depends on the project requirements and the type of data we want to describe.