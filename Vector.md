# Vector 
Vector is a class that lets you manipulate Vectors 
to create a new Vector instance you have to type 

```javascript
let myVec1 = new Vector([10, 10]) // [X, Y]
let myVec2 = new Vector([5, 5]) // [X, Y]
```

### Get the components of a vector 

```javascript
myVec1.x // 10
myVec1.y // 10
myVec1.value // [10, 10]
```

#### Add
```javascript
myVec1.add(myVec2)
console.log(myVec1.value) // [15, 15]
```
#### Sub
```javascript
myVec1.sub(myVec2)
console.log(myVec1.value) // [5, 5]
```
#### Multiply
```javascript
myVec1.mult(2)
console.log(myVec1.value) // [20, 20]
```
#### Inverse
```javascript
myVec1.inverse()
console.log(myVec1.value) // [-10, -10]
```
#### Magnitude
```javascript
console.log(myVec1.mag()) // 14.1421356
```
#### Dot
```javascript
console.log(myVec1.dot()) // 200
```
#### Normalize

#### Distance
#### Angle 
#### Copy 
#### Set the magnitude
#### Add angle
#### Limit
#### Move towards 
#### Angle between
#### Set angle
