# swe-sr-1-1

Welcome to your first short response assignment! If the code that you write is what gets your foot in the door for a job interview, how you communicate is what will get you the job. So, treat these assignments seriously! Write your responses as if you were planning on publishing them in a blog for the world to see (and, if you're confident, actually publish them!).

## Setup

For guidance on setting up and submitting this assignment, refer to the Marcy lab School Docs How-To guide for [Working with Short Response and Coding Assignments](https://marcylabschool.gitbook.io/marcy-lab-school-docs/how-tos/working-with-assignments#how-to-work-on-assignments).

Here are some useful commands to remember.

```sh
npm i                   # install dependencies
git checkout -b draft   # switch to the draft branch before starting

git add -A              # add a changed file to the staging area
git commit -m 'message' # create a commit with the changes
git push                # push the new commit to the remote repo
```

## Prompt

Imagine you are teaching a brand new programmer a brief lesson about functions and function calls. Your lesson should have the following components:

* A technical definition ("According to MDN, a function is...").
* An explanation of the concept with an analogy ("You can think of a function a ...")
* An example of the syntax for an arrow function using a JavaScript code block (triple backticks)
* An explanation of the syntax using the terms **arrow function**, **parameter**, **code block**, **return statement**, and **call/invoke**.

Below, we've provided an outline for your response but feel free to modify it as you see fit.

### Response
According to MDN, a function is a set of instructions that performs a specific task and return data.

You can think of a function like a worker at a sports analytics company. Let's say that this worker is assigned  to calculate the speed of every horse in a race event. Instead of manually repeating the same steps for each horse like converting race time to seconds, they can use a function to do it for them. Functions help compute repeated tasks with different inputs, to shorten your code and reducing errors.


```javascript
const average_speed_per_hours = (miles, time) => {
    let t = time.split(":");
    let minutes = Number(t[0]);
    let seconds = Number(t[1]);

    // convert total time to hours
    let totalHours = (minutes * 60 + seconds) / 3600;
    let speed = miles / totalHours;

    // calculate speed in miles per hour
    return Math.round(speed * 100) / 100;
};

// Horse A
console.log(average_speed_per_hours(1.5, "1:05"));  // 83.08 mph
// Horse B
console.log(average_speed_per_hours(1.5, "1:50"));  // 49.09 mph
// Horse C
console.log(average_speed_per_hours(1.5, "1:38"));  // 55.1 mph
```
The `average_speed_per_hours` function is an arrow function that takes two parameters: `miles` representing the horse's race distance as a number and `time` representing the horse's race time in the format `minutes:seconds`. Inside the function, the time string is split into minutes and seconds, which are then converted into `totalHours`. The speed is then calculated using the formula `miles / totalHours`, resulting in the average speed in miles per hour (mph). The function returns this speed, rounded to two decimal places. Finally, the function is called with each horse’s race time and distance to compute their average speed.

By using a function, we avoid repeating the same logic for every horse. Instead, we just reuse the same function with different input values.
