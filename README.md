# Interview Questions and Answers

## Question 1

Write a function that figures out the maximum profit you could make from an Array list of stock prices. Have to buy before you sell, no shorting.
For example:

stock_prices_yesterday = [10, 7, 5, 8, 11, 9]

get_max_profit(stock_prices_yesterday)

# Returns 6 (buying for $5 and selling for $11)

getMaxProfit([10, 7, 9, 8, 11, 5]);

# returns 4

[10, 7, 5, 8, 11, 9]
[10, 7, 5, 8, 11, 9, 4] //min occurs after max
[10, 7, 5, 8, 9, 4] //max occurs first.
[10, 9, 8, 7, 6, 5] // -ve profit

### Answer

```javascript
function getMaxProfit(stockPricesYesterday) {
  // make sure we have at least 2 prices
  if (stockPricesYesterday.length < 2) {
    throw new Error(
      "Getting a profit requires at least 2 prices",
    );
  }

  // we'll greedily update minPrice and maxProfit, so we initialize
  // them to the first price and the first possible profit
  var minPrice = stockPricesYesterday[0];
  var maxProfit =
    stockPricesYesterday[1] - stockPricesYesterday[0];

  // start at the second (index 1) time
  // we can't sell at the first time, since we must buy first,
  // and we can't buy and sell at the same time!
  // if we started at index 0, we'd try to buy /and/ sell at time 0.
  // this would give a profit of 0, which is a problem if our
  // maxProfit is supposed to be /negative/--we'd return 0!
  for (var i = 1; i < stockPricesYesterday.length; i++) {
    var currentPrice = stockPricesYesterday[i];

    // see what our profit would be if we bought at the
    // min price and sold at the current price
    var potentialProfit = currentPrice - minPrice;

    // update maxProfit if we can do better
    maxProfit = Math.max(maxProfit, potentialProfit);

    // update minPrice so it's always
    // the lowest price we've seen so far
    minPrice = Math.min(minPrice, currentPrice);
  }

  return maxProfit;
}

var stockPricesYesterday = [10, 7, 5, 8, 11, 9];
getMaxProfit(stockPricesYesterday);
```

https://gist.github.com/jenjwong/c16d2b235c4c9aa931d3

## Question 2

You have an array of integers, and for each index you want to find the product of every integer except the integer at that index. Write a function getProductsOfAllIntsExceptAtIndex() that takes an array of integers and returns an array of the products.

For example, given:

[1, 7, 3, 4]

your function would return:

[84, 12, 28, 21]

by calculating:

[7*3*4, 1*3*4, 1*7*4, 1*7*3]

Do not use division in your solution.

### Answer

```javascript
function getProductsOfAllIntsExceptAtIndex(arrayOfItems) {
  let arrayOfProducts = [];
  for (let i = 0; i < arrayOfItems.length; i++) {
    let afterItems = arrayOfItems.slice(i + 1);
    let beforeItems = arrayOfItems.filter(
      function (element, index) {
        return index < i;
      },
    );
    let combinedArray = afterItems.concat(beforeItems);
    let product = combinedArray.reduce(
      function (accumulator, currentValue) {
        return accumulator * currentValue;
      },
    );
    arrayOfProducts.push(product);
  }
  return arrayOfProducts;
}
```

Steps O(n^2) // nested loops

// https://gist.github.com/primaryobjects/114a3014083da436d87752de36a1aeb9

//HINT: Idea is to get everything to left of value multipled then everything to the right and merge.
https://www.geeksforgeeks.org/a-product-array-puzzle/

### My answer

```javascript
var theArray = [2, 4, 6, 8];

function getProductsOfAllIntsExceptAtIndex(arrayOfItems) {
  var temp = 1;
  var numOfArrayItems = arrayOfItems.length;
  var resultArray = new Array(numOfArrayItems);

  for (var i = 0; i < numOfArrayItems; i++) {
    resultArray[i] = temp;
    temp *= arrayOfItems[i];
  }

  console.log(resultArray);
  temp = 1;

  for (var j = numOfArrayItems - 1; j >= 0; j--) {
    resultArray[j] *= temp;
    temp *= arrayOfItems[j];
  }

  return resultArray;
}
```

## Question 3

Your quirky boss collects rare, old coins...They found out you're a programmer and asked you to solve something they've been wondering for a long time. Write a function that, given:

an amount of money
a list of coin denominations
computes the number of ways to make the amount of money with coins of the available denominations.

Example: for amount= 4 (4¢) and denominations=[1,2,3] (1¢, 2¢ and 3¢), your program would output 4—the number of ways to make 44¢ with those denominations:

1¢, 1¢, 1¢, 1¢
1¢, 1¢, 2¢
1¢, 3¢
2¢, 2¢

### Answer

```javascript
let combos = [];
const reducer = (accumulator, currentValue) => {
  return accumulator + currentValue;
};

let generator = (
  amount,
  denominations,
  pastUsedDenomiations = [],
) => {
  //base case
  if (pastUsedDenomiations.length == 0) {
  } else if (
    pastUsedDenomiations.reduce(reducer) === amount
  ) {
    combos.push(pastUsedDenomiations);
  } else if (
    pastUsedDenomiations.reduce(reducer) > amount
  ) {
    return null;
  }

  denominations.forEach((denom) => {
    let pastUsedDenomiationsCopy1 =
      pastUsedDenomiations.slice(0);
    pastUsedDenomiationsCopy1.push(denom);
    generator(
      amount,
      denominations,
      pastUsedDenomiationsCopy1,
    );
  });
};

generator(8, [1, 2, 3], []);

console.log(combos);
```

basically store past denominators in array and if the particular combination totals the amount store it. Kind of a brute force way of doing things.
https://repl.it/@steven4354/TenderDarkkhakiVixen

```javascript
var array_of_change = new Array();

function getChange(
  amountLeft,
  denominationsLeft,
  amount_array,
) {
  //base case, we hit amount exactly.
  //or we overshot the amount

  if (amountLeft === 0) {
    array_of_change.push(amount_array);
    return;
  } else if (amountLeft < 0) {
    return;
  }

  if (denominationsLeft.length === 0) {
    return 0;
  }

  //choose a current coin
  let currentCoin = denominationsLeft[0];
  let restOfCoins = denominationsLeft.slice(1);

  //see how many possibilities we can get for each number of times we use current coin
  while (amountLeft >= 0) {
    getChange(
      amountLeft,
      restOfCoins,
      amount_array.slice(0),
    );
    amountLeft -= currentCoin;
    amount_array.push(currentCoin);
  }
}
```

Side Note: This can be modified if just want the number of ways to make change.

```javascript
function changePossibilitiesTopDown(
  amountLeft,
  denominationsLeft,
) {
  //base case, we hit amount exactly.
  //or we overshot the amount

  if (amountLeft === 0) return 1;
  else if (amountLeft < 0) return 0;

  if (denominationsLeft.length === 0) return 0;

  console.log(
    "checking ways to make " +
      amountLeft +
      " with " +
      denominationsLeft,
  );

  //choose a current coin
  var currentCoin = denominationsLeft[0];
  var restOfCoins = denominationsLeft.slice(1);

  var numPossibilities = 0;
  //see how many possibilities we can get for each number of times we use current coin
  while (amountLeft >= 0) {
    numPossibilities += changePossibilitiesTopDown(
      amountLeft,
      restOfCoins,
    );
    amountLeft -= currentCoin;
  }

  return numPossibilities;
}
```

Another version of this is "Count number of ways to reach a given score in a game.
https://www.geeksforgeeks.org/count-number-ways-reach-given-score-game/

### Question 3a

You are given coins of different denominations and a total amount of money amount. Write a function to compute the fewest number of coins that you need to make up that amount. If that amount of money cannot be made up by any combination of the coins, return -1.

```javascript
let minimalWay = [];

const getMinimalWayToMakeChange = (
  amountLeft,
  arrayOfCoins,
  currentPossibility,
) => {
  //have the current minimal way.
  if (
    amountLeft === 0 &&
    (minimalWay.length === 0 ||
      currentPossibility.length < minimalWay.length)
  ) {
    minimalWay = currentPossibility;

    console.log("Current minimal way is: " + minimalWay);

    return;
  } else if (amountLeft < 0) {
    return;
  }

  for (let i = 0; i < arrayOfCoins.length; i++) {
    let currentCoin = arrayOfCoins[i];
    let currAmountLeft = amountLeft - currentCoin;

    //re-initialize so that currentWay doesn't have coin from last iteration.
    //let currentWay = currentPossibility;
    //console.log("i is : "+i+" curr way "+currentWay+" and "+currentPossibility);

    if (currAmountLeft >= 0) {
      getMinimalWayToMakeChange(
        currAmountLeft,
        arrayOfCoins,
        currentPossibility.concat(currentCoin),
      );
    }
  }

  return minimalWay;
};

//getMinimalWayToMakeChange(15, [11,4,1], []);
//getMinimalWayToMakeChange(15, [4,1,11], []);
//getMinimalWayToMakeChange(15, [1,4,11], []);

//getMinimalWayToMakeChange(16, [11,4,1], []);
//getMinimalWayToMakeChange(16, [1,4,11], []);
//getMinimalWayToMakeChange(16, [4,1,11], []);

//getMinimalWayToMakeChange(22, [11,4,1], []);
//getMinimalWayToMakeChange(22, [1,4,11], []);
//getMinimalWayToMakeChange(22, [4,1,11], []);

//getMinimalWayToMakeChange(16, [11,4, 8 ,1], []);
//getMinimalWayToMakeChange(16, [1,4,8,11], []);
//getMinimalWayToMakeChange(16, [4,1,8, 11], []);
```

### Another way

```javascript
let minimumCoinSet;

function getMinimumCoins(
  arrayOfCoins,
  amt,
  currComboArr = [],
) {
  if (amt === 0) {
    if (!minimumCoinSet) {
      minimumCoinSet = currComboArr;
    } else if (
      currComboArr.length < minimumCoinSet.length
    ) {
      minimumCoinSet = currComboArr;
    }
  }

  let remainingAmt = amt;
  let newComboArr = currComboArr.slice(0);

  for (let i = 0; i < arrayOfCoins.length; i++) {
    let currentCoin = arrayOfCoins[i];
    let remainingAmt = amt;
    remainingAmt -= currentCoin;

    if (remainingAmt >= 0) {
      getMinimumCoins(
        arrayOfCoins,
        remainingAmt,
        newComboArr.concat(currentCoin),
      );
    }
  }
}
```

https://medium.com/@omergoldberg/algorithms-in-js-making-change-bc5dec257e97
//make change with memo-ize.

## Question 4

Your quirky boss collects rare, old coins...They found out you're a programmer and asked you to solve something they've been wondering for a long time. Write a function that, given:

an amount of money
a list of coin denominations
computes the number of ways to make the amount of money with coins of the available denominations.

Example: for amount= 4 (4¢) and denominations=[1,2,3] (1¢, 2¢ and 3¢), your program would output 4—the number of ways to make 44¢ with those denominations:

1¢, 1¢, 1¢, 1¢
1¢, 1¢, 2¢
1¢, 3¢
2¢, 2¢

### Answer

```javascript
//first cut

function doRangesOverlap(x1, width1, x2, width2) {
  var range1 = { start: x1, end: x1 + width1 };
  var range2 = { start: x2, end: x2 + width2 };

  if (
    (range1.end >= range2.start &&
      range1.end <= range2.end) ||
    (range1.start >= range2.start &&
      range1.start <= range2.end)
  ) {
    return true;
  } else if (
    (range2.end >= range1.start &&
      range2.end <= range1.end) ||
    (range2.start >= range1.start &&
      range2.start <= range1.end)
  ) {
    return true;
  }

  return false;
}

function doRectanglesOverlap(rect1, rect2) {
  var doesXRangeOverlap = doRangesOverlap(
    rect1.leftX,
    rect1.width,
    rect2.leftX,
    rect2.width,
  );
  var doesYRangeOverlap = doRangesOverlap(
    rect1.bottomY,
    rect1.height,
    rect2.bottomY,
    rect2.height,
  );

  if (doesXRangeOverlap && doesYRangeOverlap) return true;
  else return false;
}
```

```javascript
/*

var rect1 = {leftX:3, bottomY:1, width:3, height:3};
var rect2 = {leftX:4, bottomY:2, width:1, height:1};
console.log(doRectanglesOverlap(rect1, rect2));
//contained within

var rect3 = {leftX:3, bottomY:1, width:3, height: 3};
var rect4 = {leftX:4, bottomY:2, width:3, height: 3};
console.log(doRectanglesOverlap(rect3, rect4));
//contained part.

var rect5 = {leftX:3, bottomY:1, width:3, height: 3};
var rect6 = {leftX:6, bottomY:1, width:2, height: 2};
console.log(doRectanglesOverlap(rect5, rect6));
//touching one point

var rect7 = {leftX:3, bottomY:1, width:3, height: 3};
var rect8 = {leftX:7, bottomY:1, width:2, height: 2};
console.log(doRectanglesOverlap(rect7, rect8));
//not touching.

console.log(findXOverlap(3, 3, 4, 1)); //return true.
console.log(findXOverlap(4, 1, 3, 3)); //return true.
console.log(findXOverlap(1, 3, 3, 3)); //return true.
console.log(findXOverlap(3, 3, 1, 3)); //return true.
console.log(findXOverlap(3, 3, 5, 2)); //return true.
console.log(findXOverlap(5, 2, 3, 3)); //return true.
console.log(findXOverlap(3, 3, 8, 1)); //return false.
console.log(findXOverlap(8, 1, 3, 3)); //return false.
*/
```

### Another solution

```javascript
function findRangeOverlap(
  point1,
  length1,
  point2,
  length2,
) {
  // find the highest start point and lowest end point.
  // the highest ("rightmost" or "upmost") start point is
  // the start point of the overlap.
  // the lowest end point is the end point of the overlap.
  var highestStartPoint = Math.max(point1, point2);
  var lowestEndPoint = Math.min(
    point1 + length1,
    point2 + length2,
  );

  // return null overlap if there is no overlap
  if (highestStartPoint >= lowestEndPoint) {
    return { startPoint: null, overlapLength: null };
  }

  // compute the overlap length
  var overlapLength = lowestEndPoint - highestStartPoint;

  return {
    startPoint: highestStartPoint,
    overlapLength: overlapLength,
  };
}

function findRectangularOverlap(rect1, rect2) {
  // get the x and y overlap points and lengths
  var xOverlap = findRangeOverlap(
    rect1.leftX,
    rect1.width,
    rect2.leftX,
    rect2.width,
  );
  var yOverlap = findRangeOverlap(
    rect1.bottomY,
    rect1.height,
    rect2.bottomY,
    rect2.height,
  );

  // return null rectangle if there is no overlap
  if (!xOverlap.overlapLength || !yOverlap.overlapLength) {
    return {
      leftX: null,
      bottomY: null,
      width: null,
      height: null,
    };
  }

  return {
    leftX: xOverlap.startPoint,
    bottomY: yOverlap.startPoint,
    width: xOverlap.overlapLength,
    height: yOverlap.overlapLength,
  };
}
```

https://javascriptinterviewquestions.com/rectangular-love/

## Question 5

Write a class TempTracker with these methods:
insert()—records a new temperature
get_max()—returns the highest temp we've seen so far
get_min()—returns the lowest temp we've seen so far
get_mean()—returns the mean ↴ of all temps we've seen so far
get_mode()—returns a mode ↴ of all temps we've seen so far
Optimize for space and time. Favor speeding up the getter methods get_max(), get_min(), get_mean(), and get_mode() over speeding up the insert() method.
get_mean() should return a float, but the rest of the getter methods can return integers. Temperatures will all be inserted as integers. We'll record our temperatures in Fahrenheit, so we can assume they'll all be in the range 0..1100..1100..110.
If there is more than one mode, return any of the modes.

### Answer

```javascript
//my first crack.

function TempTracker() {
  var self = this;
  var temperatures = new Array();
  this.insert = function (newTemp) {
    temperatures.push(newTemp);
  };
  this.getMin = function () {
    temperatures.sort(function (a, b) {
      return a - b;
    });
    return temperatures[0];
  };
  this.getMax = function () {
    temperatures.sort(function (a, b) {
      return a - b;
    });
    var lastIndex = temperatures.length - 1;
    return temperatures[lastIndex];
  };
  this.getMean = function () {
    var mean = 0;
    var total = 0;
    for (var i = 0; i < temperatures.length; i++) {
      total += temperatures[i];
    }
    mean = total / temperatures.length;
    return mean;
  };
  this.getMode = function () {
    var tempCountArray = new Array();
    for (var i = 0; i < temperatures.length; i++) {
      var currentNum = temperatures[i];
      var currCount = tempCountArray[currentNum];
      if (typeof currCount === "undefined") {
        currCount = 0;
      }

      tempCountArray[currentNum] = currCount + 1;
    }
    tempCountArray.sort(function (a, b) {
      return a - b;
    });
    var lastIndex = tempCountArray.length - 1;
    return lastIndex;
  };
}

var tempTracker = new TempTracker();
tempTracker.insert(1);
tempTracker.insert(2);
tempTracker.insert(3);
tempTracker.insert(2);
tempTracker.insert(3);
console.log(tempTracker.getMin());
console.log(tempTracker.getMax());
console.log(tempTracker.getMode());
console.log(tempTracker.getMean());

var tempTracker2 = new TempTracker();
tempTracker.insert(0);
tempTracker.insert(-5);
tempTracker.insert(10);
tempTracker.insert(40);
tempTracker.insert(70);
tempTracker.insert(70);
tempTracker.insert(70);
tempTracker.insert(-3);
```

### Alternate solution

```javascript
class TempTracker {
  constructor() {
    this._lastTemp;
    this._maxTemp;
    this._minTemp;
    this._meanTemp;
    this._accTemp = 0;
    this._counter = 0;

    this._modes = [];
    for (let i = 0; i < 111; i++) {
      this._modes[i] = 0;
    }
    this._maxOccurence = 0;
    this._modeTemp;
  }

  insert(temp) {
    this._lastTemp = temp;
    this._counter++;
    this._accTemp += temp;
    this._meanTemp = this._accTemp / this._counter;

    //modes
    this._modes[temp]++;
    if (this._modes[temp] > this._maxOccurence) {
      this._maxOccurence++;
      this._modeTemp = temp;
    }

    if (!this._maxTemp) {
      this._maxTemp = temp;
    }

    if (!this._minTemp) {
      this._minTemp = temp;
    }

    if (temp >= this._maxTemp) {
      this._maxTemp = temp;
    }

    if (temp <= this._minTemp) {
      this._minTemp = temp;
    }
  }

  getMax() {
    return this._maxTemp;
  }

  getMin() {
    return this._minTemp;
  }

  getMean() {
    return this._meanTemp;
  }

  getMode() {
    return this._modeTemp;
  }
}

let temp = new TempTracker();
temp.insert(90);
temp.insert(92);
temp.insert(98);
temp.insert(94);
temp.insert(94);
temp.insert(92);
console.log("max", temp.getMax());
console.log("min", temp.getMin());
console.log("mode", temp.getMean());
console.log("mode", temp.getMode());
```

// https://repl.it/@ssitu001/TempTracker

## Question 6

Write a function to see if a binary tree is "superbalanced" (a new tree property we just made up). A tree is "superbalanced" if the difference between the depths of any two leaf nodes is no greater than one.

The depth of a node is the number of edges from the root to the node.

Binary search tree reading
https://khan4019.github.io/front-end-Interview-Questions/bst.html
http://user.it.uu.se/~justin/Teaching/PK2/Slides/AVLtrees.pdf
http://www.cs.armstrong.edu/liang/animation/web/AVLtrees.pdf
https://www.geeksforgeeks.org/how-to-determine-if-a-binary-tree-is-balanced/

Binary Search Tree Traversal
https://en.wikipedia.org/wiki/Tree_traversal

Uses of a stack
https://www.geeksforgeeks.org/stack-data-structure-introduction-program/
Think undo, redo & tree traversal.

```javascript
function Node(val) {
  this.value = val;
  this.left = null;
  this.right = null;
}

function BinarySearchTree() {
  this.root = null;
}

BinarySearchTree.prototype.push = function (val) {
  var root = this.root;

  if (!root) {
    this.root = new Node(val);
    return;
  }

  var currentNode = root;
  var newNode = new Node(val);

  while (currentNode) {
    if (val < currentNode.value) {
      if (!currentNode.left) {
        currentNode.left = newNode;
        break;
      } else {
        currentNode = currentNode.left;
      }
    } else {
      if (!currentNode.right) {
        currentNode.right = newNode;
        break;
      } else {
        currentNode = currentNode.right;
      }
    }
  }
};
```

```javascript
/*
var bst = new BinarySearchTree();
bst.push(12);
bst.push(8);
bst.push(18);
bst.push(17);
bst.push(5);
bst.push(11);
bst.push(4);
bst.push(16);
bst.push(15);
*/
```

An empty tree is height-balanced. A non-empty binary tree T is balanced if:

1. Left subtree of T is balanced
2. Right subtree of T is balanced
3. The difference between heights of left subtree and right subtree is not more than 1.

### My answer

```javascript
function getHeightOfSubTree(subTree) {
  if (subTree.left === null && subTree.right === null) {
    return 1;
  } else if (subTree.left !== null) {
    return 1 + getHeightOfSubTree(subTree.left);
  } else if (subTree.right !== null) {
    return 1 + getHeightOfSubTree(subTree.right);
  }
}

function isBalancedBST(binaryTree) {
  var leftSubTree = binaryTree.root.left;
  var rightSubTree = binaryTree.root.right;
  if (leftSubTree === null && rightSubTree === null) {
    return true;
  } else {
    var heightOfLeftSubTree =
      getHeightOfSubTree(leftSubTree);
    var heightOfRightSubTree =
      getHeightOfSubTree(rightSubTree);

    var leftMinusRight =
      heightOfLeftSubTree - heightOfRightSubTree;
    var rightMinusLeft =
      heightOfRightSubTree - heightOfLeftSubTree;

    if (
      leftMinusRight <= 1 ||
      leftMinusRight >= -1 ||
      rightMinusLeft <= 1 ||
      rightMinusLeft <= -1
    ) {
      return true;
    } else {
      return false;
    }
  }
}
```

However, this checks the height of each subtree. If the height of each sub-tree is within 1 of each other some other sub-trees might not be within 1 of each other.
We are trying to make sure all of the leaf nodes are of the same depth.

### Answer from : //https://quizlet.com/142964310/interview-cake-problems-flash-cards/

```javascript
function isBalanced(treeRoot) {
  var depths = []; // we short-circuit as soon as we find more than 2

  // nodes will store pairs of a node and the node's depth
  var nodes = [];
  nodes.push([treeRoot, 0]);

  while (nodes.length) {
    // pop a node and its depth from the top of our stack
    var nodePair = nodes.pop();
    var node = nodePair[0],
      depth = nodePair[1];

    // case: we found a leaf
    if (!node.left && !node.right) {
      // we only care if it's a new depth
      if (depths.indexOf(depth) < 0) {
        depths.push(depth);

        // two ways we might now have an unbalanced tree:
        // 1) more than 2 different leaf depths
        // 2) 2 leaf depths that are more than 1 apart
        if (
          depths.length > 2 ||
          (depths.length === 2 &&
            Math.abs(depths[0] - depths[1]) > 1)
        ) {
          return false;
        }
      }
    } else {
      if (node.left) {
        nodes.push([node.left, depth + 1]);
      }

      if (node.right) {
        nodes.push([node.right, depth + 1]);
      }
    }
  }
  return true;
}
```

## Question 7

Write a function to check that a binary tree is a valid binary search tree.

### Answer from: https://javascriptinterviewquestions.com/binary-search-tree-checker/

```javascript
function isBinarySearchTree(treeRoot) {
  // start at the root, with an arbitrarily low lower bound
  // and an arbitrarily high upper bound
  var nodeAndBoundsStack = [];
  nodeAndBoundsStack.push({
    node: treeRoot,
    lowerBound: -Infinity,
    upperBound: Infinity,
  });

  // depth-first traversal
  while (nodeAndBoundsStack.length) {
    var nodeAndBounds = nodeAndBoundsStack.pop();
    var node = nodeAndBounds.node,
      lowerBound = nodeAndBounds.lowerBound,
      upperBound = nodeAndBounds.upperBound;

    // if this node is invalid, we return false right away
    if (
      node.value <= lowerBound ||
      node.value >= upperBound
    ) {
      return false;
    }

    if (node.left) {
      // this node must be less than the current node
      nodeAndBoundsStack.push({
        node: node.left,
        lowerBound: lowerBound,
        upperBound: node.value,
      });
    }
    if (node.right) {
      // this node must be greater than the current node
      nodeAndBoundsStack.push({
        node: node.right,
        lowerBound: node.value,
        upperBound: upperBound,
      });
    }
  }

  // if none of the nodes were invalid, return true
  // (at this point we have checked all nodes)
  return true;
}
```

## Question 8

Suppose we had an array of n integers sorted in ascending order. How quickly could we check if a given integer is in the array?

Addt’l read:   
 http://bigocheatsheet.com/
http://www.corejavainterviewquestions.com/idiots-guide-big-o/
http://www.cs.armstrong.edu/liang/animation/web/BinarySearch.html
https://www.mathsisfun.com/algebra/exponents-logarithms.html
https://stackoverflow.com/questions/1569702/is-big-ologn-log-base-e
https://repl.it/repls/TestyIgnorantArchives

### Answer

O(log n)

Log28 = 3. Log2X asks what number do i have to raise 2 to get X?

Number (X)
Result of Log2
2
1
4
2
8
3
16
4
32
5
64
6
128
7
256
8
512
9
1024
10

https://repl.it/@kes18/Binary-Search

## Question 9

I want to learn some big words so people think I'm smart. I opened up a dictionary to a page in the middle and started flipping through, looking for words I didn't know. I put each word I didn't know at increasing indices in a huge array I created in memory. When I reached the end of the dictionary, I started from the beginning and did the same thing until I reached the page I started at.

Now I have an array of words that are mostly alphabetical, except they start somewhere in the middle of the alphabet, reach the end, and then start from the beginning of the alphabet. In other words, this is an alphabetically ordered array that has been "rotated." For example:

var words = [
'ptolemaic',
'retrograde',
'supplant',
'undulate',
'xenoepist',
'asymptote', // <-- rotates here!
'babka',
'banoffee',
'engender',
'karpatka',
'othellolagkage',
];

Write a function for finding the index of the "rotation point," which is where I started working from the beginning of the dictionary. This array is huge (there are lots of words I don't know) so we want to be efficient here.

### My answer

From https://repl.it/repls/ImpishColossalScope :

```javascript
function rotationPoint(wordArray) {
  var left = 0;
  var right = Math.ceil(wordArray.length / 2);

  while (left !== right) {
    var firstLetterOfLeft = wordArray[left][0];
    var firstLetterOfRight = wordArray[right][0];

    if (firstLetterOfRight > firstLetterOfLeft) {
      left = right;
      right = wordArray.length;
    } else if (firstLetterOfRight < firstLetterOfLeft) {
      if (wordArray[right][0] < wordArray[right - 1][0])
        return right;
      else left = left + Math.ceil((right - left) / 2);
    }
  }
}
```

```javascript
var exampleWords = [
  "ptolemaic",
  "retrograde",
  "supplant",
  "undulate",
  "xenoepist",
  "zenotype",
  "asymptote", // <-- rotates here!
  "babka",
  "banoffee",
  "engender",
  "karpatka",
  "othellolagkage",
];
```

### A binary search implementation

```javascript
var words = [
  "over",
  "ptolemaic",
  "retrograde",
  "supplant",
  "undulate",
  "xenoepist",
  "zebra",
  "asymptote",
  "babka",
  "banoffee",
  "engender",
  "karpatka",
  "othellolagkage",
];

function findInflectionPoint(arrayOfWords) {
  let start = 0;
  let end = arrayOfWords.length - 1;

  while (arrayOfWords[start] > arrayOfWords[end]) {
    let midPoint = Math.floor((start + end) / 2);

    if (arrayOfWords[midPoint] > arrayOfWords[end]) {
      start = midPoint + 1;
    } else {
      end = midPoint;
    }
  }

  return start;
}
//https://stackoverflow.com/questions/2796413/binary-search-to-find-the-rotation-point-in-a-rotated-sorted-list
```

## Question 10

Write a function fib() that takes an integer n and returns the nth Fibonacci number.

### My answer

```javascript
function fib(n) {
  if (n === 0) {
    return 0;
  } else if (n <= 2) {
    return 1;
  } else {
    return fib(n - 1) + fib(n - 2);
  }
}
```

### Another answer from

https://medium.com/developers-writing/fibonacci-sequence-algorithm-in-javascript-b253dc7e320e :

```javascript
function fibonacci(num, memo) {
  memo = memo || {};

  if (memo[num]) return memo[num];
  if (num <= 1) return 1;

  return (memo[num] =
    fibonacci(num - 1, memo) + fibonacci(num - 2, memo));
}
```

## Question 11

You've built an inflight entertainment system with on-demand movie streaming.

Users on longer flights like to start a second movie right when their first one ends, but they complain that the plane usually lands before they can see the ending. So you're building a feature for choosing two movies whose total runtimes will equal the exact flight length.

Write a function that takes an integer flightLength (in minutes) and an array of integers movieLengths (in minutes) and returns a boolean indicating whether there are two numbers in movieLengths whose sum equals flightLength.

When building your function:

    Assume your users will watch exactly two movies
    Don't make your users watch the same movie twice
    Optimize for runtime over memory

### My answer

```javascript
//one possible optimization is to begin the search for the second movie after first one.

var arrayOfMovieLengths = [
  60, 75, 70, 45, 120, 135, 145, 150, 130,
];

function findTwoMoviesForFlight(totalFlightTime) {
  arrayOfMovieLengths.sort(function (a, b) {
    return a - b;
  });

  var i = 0,
    totalMovieTime = 0;
  while (
    i < arrayOfMovieLengths.length &&
    totalMovieTime < totalFlightTime
  ) {
    var firstMovie = arrayOfMovieLengths[i];
    var remainingTime = totalFlightTime - firstMovie;
    var secondMovie = findMovieHelper(
      remainingTime,
      arrayOfMovieLengths,
      i,
    );

    totalMovieTime = firstMovie + secondMovie;
    i++;
  }

  if (totalMovieTime === totalFlightTime) {
    console.log(
      "First movie is: " +
        firstMovie +
        " and second movie is: " +
        secondMovie,
    );
  } else {
    console.log("No movies found!");
  }
}

function findMovieHelper(
  movieLength,
  tempArrayOfMovieLengths,
  currIndex,
) {
  var midPoint = Math.ceil(
    (tempArrayOfMovieLengths.length - 1) / 2,
  );
  var midPointValue = tempArrayOfMovieLengths[midPoint];

  if (
    tempArrayOfMovieLengths.length === 1 &&
    midPointValue !== movieLength
  ) {
    return -1;
  } else if (
    midPointValue === movieLength &&
    currIndex !== midPoint
  ) {
    return midPointValue;
  } else if (midPointValue > movieLength) {
    return findMovieHelper(
      movieLength,
      tempArrayOfMovieLengths.slice(0, midPoint),
      currIndex,
    );
  } else {
    return findMovieHelper(
      movieLength,
      tempArrayOfMovieLengths.slice(midPoint),
      currIndex,
    );
  }
}
```

### Another answer from https://repl.it/@jeffchiu605/DetailedSubtleIcelandichorse :

```javascript
const getPerfectMovies = (flightLength, movieLength) => {
  for (let i = 0; i < movieLength.length; i++) {
    for (let j = 0; j < movieLength.length; j++) {
      if (
        movieLength[j] + movieLength[i] ===
        flightLength
      ) {
        console.log(movieLength[j], movieLength[i]);
        return true;
      }
    }
  }
  return false;
};

console.log(
  getPerfectMovies(25, [5, 10, 2, 45, 20, 44, 6]),
);
```

// faster version using a set -> what the heck is a set? I don't know but this has O(n) time and
// O(n) space. Using hash-based data structures like objects or sets is so common in coding challenge
// solutions, it should always be your first thought. Ask if you can save time by using an object.

```javascript
const canTwoMoviesFillFLight = (
  movieLengths,
  flightLength,
) => {
  // movie lengths we've seen so far
  let movieLengthsSeen = new Set();

  for (let i = 0; i < movieLengths.length; i++) {
    let firstMovieLength = movieLengths[i];

    let matchingSecondMovieLength =
      flightLength - firstMovieLength;
    if (movieLengthsSeen.has(matchingSecondMovieLength)) {
      return true;
    }
    movieLengthsSeen.add(firstMovieLength);
  }
  return false;
};
```

Answer:
https://stackoverflow.com/questions/9656789/find-2-numbers-in-an-unsorted-array-equal-to-a-given-sum

## Question 12

Implement a queue ↴ with 2 stacks. ↴ Your queue should have an enqueue and a dequeue method and it should be "first in first out" (FIFO).

Optimize for the time cost of calls on your queue. These can be any mix of enqueue and dequeue calls. Assume you already have a stack implementation and it gives O(1)O(1)O(1) time push and pop.

### Answer: http://www.ritambhara.in/implementing-a-queue-using-two-stacks/

```javascript
//My answer with O(1) enqueue time.
//stack last in first out, think a stack of books
//queue first in first out think a line at the store.

function Queue() {
  var data = [];

  this.enqueue = function (value) {
    data.push(value);
  };

  this.dequeue = function () {
    var reverseData = [];

    while (data.length) {
      var value = data.pop();
      reverseData.push(value);
    }

    var dequeueValue = reverseData.pop();

    while (reverseData.length) {
      var reverseValue = reverseData.pop();
      data.push(reverseValue);
    }

    return dequeueValue;
  };
}
```

## Question 13

You want to be able to access the largest element in a stack.

You've already implemented this Stack class:
function Stack() {
// initialize an empty array
this.items = [];
}

// push a new item to the last index
Stack.prototype.push = function(item) {
this.items.push(item);
};

// remove the last item
Stack.prototype.pop = function() {

    // if the stack is empty, return null
    // (it would also be reasonable to throw an exception)
    if (!this.items.length) {
    	return null;
    }
    return this.items.pop();

};

// see what the last item is
Stack.prototype.peek = function() {
if (!this.items.length) {
return null;
}
return this.items[this.items.length -1];
};
JavaScript
Use your Stack class to implement a new class MaxStack with a method getMax() that returns the largest element in the stack. getMax() should not remove the item.

### Answer

```javascript
function MaxStack() {
  this.stackOfNums = new Stack();
  this.maxStackOfNums = new Stack();
}

MaxStack.prototype.push = function (num) {
  this.stackOfNums.push(num);

  if (this.maxStackOfNums.length === 0)
    this.maxStackOfNums.push();

  var currMax = this.maxStackOfNums.peek();
  var newMax;
  if (num > currMax) {
    newMax = num;
  } else {
    newMax = currMax;
  }

  this.maxStackOfNums.push(newMax);
};

MaxStack.prototype.getMax = function () {
  return this.maxStackOfNums.peek();
};

MaxStack.prototype.pop = function () {
  this.stackOfNums.pop();
  this.maxStackOfNums.pop();
};
```

### Answer from https://javascriptinterviewquestions.com/largest-stack/ :

```javascript
function MaxStack() {
  this.stack = new Stack();
  this.maxesStack = new Stack();
}

// Add a new item to the top of our stack. If the item is greater
// than or equal to the last item in maxesStack, it's
// the new max! So we'll add it to maxesStack.
MaxStack.prototype.push = function (item) {
  this.stack.push(item);
  if (
    !this.maxesStack.peek() ||
    item >= this.maxesStack.peek()
  ) {
    this.maxesStack.push(item);
  }
};

// Remove and return the top item from our stack. If it equals
// the top item in maxesStack, they must have been pushed in together.
// So we'll pop it out of maxesStack too.
MaxStack.prototype.pop = function () {
  var item = this.stack.pop();
  if (item === this.maxesStack.peek()) {
    this.maxesStack.pop();
  }
  return item;
};

// The last item in maxesStack is the max item in our stack.
MaxStack.prototype.getMax = function () {
  return this.maxesStack.peek();
};
```

## Question 14

Your company delivers breakfast via autonomous quadcopter drones. And something mysterious has happened.

Each breakfast delivery is assigned a unique ID, a positive integer. When one of the company's 100 drones takes off with a delivery, the delivery's ID is added to an array, deliveryIdConfirmations. When the drone comes back and lands, the ID is again added to the same array.

After breakfast this morning there were only 99 drones on the tarmac. One of the drones never made it back from a delivery. We suspect a secret agent from Amazon placed an order and stole one of our patented drones. To track them down, we need to find their delivery ID.
Given the array of IDs, which contains many duplicate integers and one unique integer, find the unique integer.

The IDs are not guaranteed to be sorted or sequential. Orders aren't always fulfilled in the order they were received, and some deliveries get cancelled before takeoff.

### My answer

```javascript
var arrayOfDupes = [
  10, 11, 1, 11, 10, 51, 12, 101, 51, 100, 14, 14, 100, 12,
  100, 101, 51,
];

function findUniqueInt(arrayOfNums) {
  var countArray = [];

  for (var i = 0; i < arrayOfNums.length; i++) {
    var currNum = arrayOfNums[i];
    var currCount = countArray[currNum];
    if (typeof currCount === "undefined") currCount = 0;

    countArray[currNum] = ++currCount;
  }

  var ii = 0,
    currNumCount;
  while (ii < countArray.length) {
    currNumCount = countArray[ii];

    if (currNumCount === 1) break;

    ii++;
  }

  if (currNumCount === 1) {
    return ii;
  } else {
    return -1;
  }
}
```

### Answer from https://gist.github.com/isRuslan/4e5171a810a4c5e1db98:

```javascript
// O(2n): loop + loop => O(n) + O(n) space

function find_unique_hash(array) {
  var n = array.length;
  var hash = {},
    result = null;

  for (var i = 0; i < n; i++) {
    if (array[i] in hash) {
      hash[array[i]] += 1;
    } else {
      hash[array[i]] = 1;
    }
  }

  for (var j in hash) {
    if (hash[j] == 1) {
      result = j;
    }
  }

  return result;
}

return result;
```

}

## Question 15

Delete a node from a singly-linked list, given only a variable pointing to that node.
The input could, for example, be the variable b below:
function LinkedListNode(value) {
this.value = value;
this.next = null;
}

var a = new LinkedListNode('A');
var b = new LinkedListNode('B');
var c = new LinkedListNode('C');

a.next = b;
b.next = c;

deleteNode(b);

### Answer from https://javascriptinterviewquestions.com/delete-node/ :

```javascript
function deleteNode(nodeToDelete) {
  // get the input node's next node, the one we want to skip to
  var nextNode = nodeToDelete.next;

  if (nextNode) {
    // replace the input node's value and pointer with the next
    // node's value and pointer. the previous node now effectively
    // skips over the input node
    nodeToDelete.value = nextNode.value;
    nodeToDelete.next = nextNode.next;
  } else {
    // eep, we're trying to delete the last node!
    throw new Error(
      "Can't delete the last node with this method!",
    );
  }
}
```

## Question 16

You have a singly-linked list and want to check if it contains a cycle.
A singly-linked list is built with nodes, where each node has:
node.next—the next node in the list.
node.value—the data held in the node. For example, if our linked list stores people in line at the movies, node.value might be the person's name.
For example:
function LinkedListNode(value) {
this.value = value;
this.next = null;
}
A cycle occurs when a node’s next points back to a previous node in the list. The linked list is no longer linear with a beginning and end—instead, it cycles through a loop of nodes.
Write a function containsCycle() that takes the first node in a singly-linked list and returns a boolean indicating whether the list contains a cycle.

### My Answer

```javascript
function LinkedListNode(value) {
  this.value = value;
  this.next = null;
}

/*
var node1 = new LinkedListNode("A");
var node2 = new LinkedListNode("B");
var node3 = new LinkedListNode("C");
var node4 = new LinkedListNode("D");
var node5 = new LinkedListNode("E");

node1.next = node2;
node2.next = node3;
node3.next = node4;
node4.next = node5;
node5.next = node3;
*/

function containsCycle(startNode) {
  var currNode = startNode;
  var nextNode = currNode.next;
  var arrayOfNodes = new Array();

  while (nextNode !== null) {
    if (arrayOfNodes.includes(nextNode)) {
      console.log("cycle exists.");
      return;
    }
    arrayOfNodes.push(nextNode);
    currNode = nextNode;
    nextNode = currNode.next;
    //re-set currNode and nextNode.
  }

  console.log("no cycle.");
}
```

### Answer from https://javascriptinterviewquestions.com/does-this-linked-list-have-a-cycle/ :

```javascript
function containsCycle(firstNode) {
  // start both runners at the beginning
  var slowRunner = firstNode;
  var fastRunner = firstNode;

  // until we hit the end of the list
  while (fastRunner && fastRunner.next) {
    slowRunner = slowRunner.next;
    fastRunner = fastRunner.next.next;

    // case: fastRunner is about to "lap" slowRunner
    if (fastRunner === slowRunner) {
      return true;
    }
  }

  // case: fastRunner hit the end of the list
  return false;
}
```

## Question 17

Hooray! It's opposite day. Linked lists go the opposite way today.

Write a function for reversing a linked list in-place. Your function will have one input: the head of the list. Your function should return the new head of the list.

Here's a sample linked list node class:
function LinkedListNode(value) {
this.value = value;
this.next = null;
}

### Answer from https://algorithms.tutorialhorizon.com/reverse-a-linked-list/:

```javascript
function LinkedListNode(value) {
  this.value = value;
  this.next = null;
}

/*
var node1 = new LinkedListNode("A");
var node2 = new LinkedListNode("B");
var node3 = new LinkedListNode("C");
var node4 = new LinkedListNode("D");
var node5 = new LinkedListNode("E");

	console.log(node5);
	console.log(node4);
	console.log(node3);
	console.log(node2);
	console.log(node1);

node1.next = node2;
node2.next = node3;
node3.next = node4;
node4.next = node5;
*/

function reverseList(headNode) {
  var currNode = headNode,
    nextNode = null,
    prevNode = null;
  while (currNode != null) {
    nextNode = currNode.next;
    //get nextNode in list. Need to do this before switching.

    currNode.next = prevNode;
    //assign next node to previous node

    prevNode = currNode;
    currNode = nextNode;
    //re-assign pointers of next and previous node.
  }
}
```

## Question 18

You have a linked list and want to find the kth to last node.
Write a function kthToLastNode() that takes an integer k and the headNode of a singly-linked list, and returns the kth to last node in the list.
For example:
function LinkedListNode(value) {
this.value = value;
this.next = null;
}

var a = new LinkedListNode("Angel Food");
var b = new LinkedListNode("Bundt");
var c = new LinkedListNode("Cheese");
var d = new LinkedListNode("Devil's Food");
var e = new LinkedListNode("Eccles");

a.next = b;
b.next = c;
c.next = d;
d.next = e;

kthToLastNode(2, a);

### Answer based on http://www.growingwiththeweb.com/2015/08/find-the-kth-last-element-in-a-linked-list.html and https://www.thatjsdude.com/interview/linkedList.html#kthNodeFromEnd :

```javascript
function LinkedListNode(value) {
  this.value = value;
  this.next = null;
}

var a = new LinkedListNode("Angel Food");
var b = new LinkedListNode("Bundt");
var c = new LinkedListNode("Cheese");
var d = new LinkedListNode("Devil's Food");
var e = new LinkedListNode("Eccles");

a.next = b;
b.next = c;
c.next = d;
d.next = e;

kthToLastNode(2, a);

function kthToLastNode(kthIndex, headNode) {
  if (kthIndex < 1 || typeof headNode === "undefined") {
    return null;
  }

  var current = headNode;
  var nBehindCurrent = headNode;
  var i = 0;

  while (current.next !== null) {
    if (i >= kthIndex) {
      nBehindCurrent = current;
    }

    current = current.next;
    i++;
  }

  return nBehindCurrent;
}
```

## Question 19

Write a function that takes a list of characters and reverses the letters in-place.

### My answer

```javascript
function reverseStringInPlace(theString) {
  var midPoint = Math.floor((theString.length - 1) / 2);
  var strArr = theString.split("");

  var swapLetter1 = -1;
  var swapLetter2 = -1;
  if (theString.length % 2 === 1) {
    swapLetter1 = midPoint - 1;
    swapLetter2 = midPoint + 1;
  } else {
    swapLetter1 = midPoint;
    swapLetter2 = midPoint + 1;
  }

  while (swapLetter2 < theString.length) {
    var tempChar = strArr[swapLetter1];
    strArr[swapLetter1] = strArr[swapLetter2];
    strArr[swapLetter2] = tempChar;
    swapLetter1++;
    swapLetter2++;
  }

  var retStr = strArr.join("");
  return retStr;
}
```

### Answer from https://stackoverflow.com/questions/18382930/javascript-reverse-the-order-of-letters-for-each-word-in-a-string:

```javascript
string
  .split("")
  .reverse()
  .join("")
  .split(" ")
  .reverse()
  .join(" ");
```

## Question 20

Write a function that takes an array of characters and reverses the letters in-place.

### Answer

```javascript
function reverseStringInPlace(theString) {
  var midPoint = Math.floor((theString.length - 1) / 2);
  var strArr = theString.split("");

  var swapLetter1 = -1;
  var swapLetter2 = -1;
  if (theString.length % 2 === 1) {
    swapLetter1 = midPoint - 1;
    swapLetter2 = midPoint + 1;
  } else {
    swapLetter1 = midPoint;
    swapLetter2 = midPoint + 1;
  }

  while (swapLetter2 < theString.length) {
    var tempChar = strArr[swapLetter1];
    strArr[swapLetter1] = strArr[swapLetter2];
    strArr[swapLetter2] = tempChar;
    swapLetter1++;
    swapLetter2++;
  }

  var retStr = strArr.join("");
  return retStr;
}
```
