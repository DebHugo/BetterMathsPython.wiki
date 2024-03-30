![alt text](https://github.com/Dhaiven/BetterMath/blob/main/images/wiki/equation-page.png "Title")

## Usage
  ``` python
  # Create an equation
  equation = Equation("2+7*8cos(3)")
  # Resolve this equation
  equation.result() # 57.92325394625613
  ```

  Equation accept multiple math formula
  In Math | In Module | Exemple
  --- | --- | ---
  exponetial | exp | ```exp(5)```
  logarithm | log | ```log(5)```
  cosine | cos | ```cos(5)```
  sine | sin | ```sin(5)```
  tangent | tan | ```tan(5)```
  arc cosine | acos | ```acos(5)```
  arc sine | asin | ```asin(5)```
  arc tangent | atan, atan2 | ```atan(5)```
  factorial | add ``!`` at the end of number | ```5!```

  Equation accept options too
  ``` python
  equation = Equation("2+7*8cos(3)", angles=Option.RADIAN)
  ```

  Name of args | Values | Description
  --- | --- | ---
  angles | Option.DEGREES <br/> Option.RADIAN | Specifies the unit in which the value of the angles was entered