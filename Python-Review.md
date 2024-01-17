Welcome to the PHYS250 wiki!

We made this nice function.

``` python

def lucky7(test_number):
  """ check if the input number is between 1 and 10 and equal to 7 """

  if test_number > 10:
    print("ERROR! Number must be between 1 and 10")
    return 99

  elif test_number < 1:
    print("ERROR! Number must be between 1 and 10")
    return -99

  elif test_number == 7:
    print("lucky guess")
    return 1

  else:
    print("not correct - better luck next time!")
    return 0