# Grade-Converter-Program
For this program the task was to create a way to convert the marks a student got to a grade with customizable grade boundaries.

#Constants
uBound0 = 9
uBound1 = 19
uBound2 = 29
uBound3 = 39
uBound4 = 49
uBound5 = 59
uBound6 = 69
uBound7 = 79
uBound8 = 89
uBound9 = 100

# Range check
def validateStudentMark(studentMark):
    while 1 > studentMark < 100:
            print("Invalid mark.")
            print("-------------------------------------------------------------------------------------------------------------------------------------------------")
            studentMark = int(input("Enter the student's mark: "))
    return studentMark

# Mark -> Grade
def convertMarkToGrade(studentMark):
    if studentMark <= uBound0:
        grade = 0
    elif studentMark <= uBound1:
        grade = 1
    elif studentMark <= uBound2:
        grade = 2
    elif studentMark <= uBound3:
        grade = 3
    elif studentMark <= uBound4:
        grade = 4
    elif studentMark <= uBound5:
        grade = 5
    elif studentMark <= uBound6:
        grade = 6
    elif studentMark <= uBound7:
        grade = 7
    elif studentMark <= uBound8:
        grade = 8
    elif studentMark <= uBound9:
        grade = 9
    return grade

# Main program
def main():
    i = 1
    numStudents = int(input("How many student's marks are you doing: "))
    print("-------------------------------------------------------------------------------------------------------------------------------------------------")
    while i <= numStudents:
        studentMark = int(input(f"Input the {i} student's mark: "))  
        studentMark = validateStudentMark(studentMark)
        grade = convertMarkToGrade(studentMark)
        print(f"The {i} student's grade is: {grade}")
        i+=1
        print("-------------------------------------------------------------------------------------------------------------------------------------------------")

# Initiates the main program
main()
