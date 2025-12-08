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

# List of bounds for the program
boundList = [uBound1, uBound2, uBound3, uBound4, uBound5, uBound6, uBound7, uBound8, uBound9]

# Range check
def validateStudentMark(studentMark):
    while 1 > studentMark < 100:
            print("Invalid mark.")
            print("-------------------------------------------------------------------------------------------------------------------------------------------------")
            studentMark = int(input("Enter the student's mark: "))
    return studentMark

# Mark -> Grade
def convertMarkToGrade(studentMark):
    i = 0
    if studentMark <= uBound0:
        grade = "U"
    else: 
        while i <= 8:
            if studentMark <= (boundList[i]):
                grade = i+1
                break
            else:
                i+=1
    return grade

# Main program
def main():
    i = 1
    numStudents = int(input("How many student's marks are you doing: "))
    print("-------------------------------------------------------------------------------------------------------------------------------------------------")
    for i in range(1, numStudents):
        studentMark = int(input(f"Input the {i} student's mark: "))  
        studentMark = validateStudentMark(studentMark)
        grade = convertMarkToGrade(studentMark)
        print(f"The {i} student's grade is: {grade}")
        i+=1
        print("-------------------------------------------------------------------------------------------------------------------------------------------------")

# Initiates the main program
main()
