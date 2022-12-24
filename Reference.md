# Operators
CInts are set up to use either other CInts or ints for addition, subtraction and multiplication (division is not currently supported as of 1.1.0). So you can add two CInts together (the boundaries of the first are kept) or an int to a CInt.

```C#
CInt ValA = new CInt(5, 10, 0);
CInt ValB = new CInt(12, 3);

ValB.Set(6);

CInt ValC = ValA + ValB;

ValC++;

ValB--;
ValB--;
ValB--;

Console.WriteLine(ValA); //Output: 5
Console.WriteLine(ValB); //Output: 3
Console.WriteLine(ValC); //Output: 2
```

For multiplication specifically, it effectively results in the remainder (using the modulo operator) after "cycling" through the bounds however many times it's being multiplied.

# Comparison
Similar to *Operators* above, CInts can be compared to other CInts and ints. It only compares the value component of CInts, so two CInts of the same value but different limits would technically equal.
```C#
Console.WriteLine(ValA < ValB); //Output: False
Console.WriteLine(ValB >= 3); //Output: True
```

# Conversion
It mostly converts similarly to int, though I've only focused on the main ones (such as converting to a float, double etc.). In terms of the result, the conversion only converts the *Value* component.