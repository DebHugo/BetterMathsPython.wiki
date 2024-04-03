![Wiki Expression](https://github.com/Dhaiven/BetterMath/blob/main/images/wiki/2.png "Title")

## Usage
``` python
# Create an expression
expression = Expression("2+7*8cos(3)")
# Resolve this expression
expression.result() # 57.92325394625613
```

Expression accept multiple math formula
In Math | In Module | Exemple
--- | --- | ---
exponetial | exp | ```exp(0) -> 1```
logarithm (base 10 | log | ```log(10) -> 1```
logarithm (base e) | ln | ```ln(1) -> 0```
absolute value | abs | ```abs(-5) -> 5```
floor | floor | ```floor(5.2) -> 5```
ceiling | ceil | ```ceil(5.4) -> 6```
square root | sqrt | ```sqrt(4) -> 2```
cosine | cos | ```cos(0) -> 1```
sine | sin | ```sin(0) -> 0```
tangent | tan | ```tan(0) -> 0```
arc cosine | acos | ```acos(1) -> 0```
arc sine | asin | ```asin(0) -> 0```
arc tangent | atan, atan2 | ```atan(0) -> 0``` <br> ```atan2(0, 1) -> 0```
hyperbolic cosine | cosh | ```cosh(0) -> 1```
hyperbolic sine | sinh | ```sinh(0) -> 0```
hyperbolic tangent | tanh | ```tanh(0) -> 0```
factorial | add ``!`` at the end of number | ```5! -> 120```
least common multiple | lcm | ```lcm(5, 5) -> 5``` <br> ```lcm(5, 5, 4) -> 20``` <br> (as many commas as desired)
Greatest Common Divisor <br> Greatest Common Factor | gcd <br> gcf | ```gcd(10, 30, 75) -> 5``` <br> ```gcf(10, 30, 75) -> 5``` <br> (as many commas as desired)
smallest item | min | ```min(3, 1, 7, 5) -> 1``` <br> (as many commas as desired)
biggest item | max | ```max(3, 1, 7, 5) -> 7``` <br> (as many commas as desired)

Expression accept magic number
In Math | In module
--- | ---
π | pi
τ | tau
e | e

Expression accept options too
``` python
expression = Expression("2+7*8cos(3)", angles=Option.RADIAN)
```

Name of args | Values | Description
--- | --- | ---
angles | Option.DEGREES <br/> Option.RADIAN | Specifies the unit in which the value of the angles was entered