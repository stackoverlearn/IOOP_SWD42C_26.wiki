```C#
namespace Example6
{
    internal class Program
    {
        static void Main(string[] args)
        {
            /**
             * 
             * Grading System using if..else statements
             * 
             * A: mark between 90 and 100
             * B: mark between 75 and 89
             * C: mark between 65 and 74
             * D: mark between 50 and 64
             * F: otherwise (less than 50)
             * 
             */

            int mark;
            char grade;

            Console.WriteLine("Grading application");
            Console.WriteLine("===================");
            Console.Write("Please enter your mark (0-100): ");

            mark = Convert.ToInt16(Console.ReadLine()); // Same as int.Parse()

            //if ((mark < 0 ) || (mark > 100)) // Mark is invalid
            //{
            //    Console.WriteLine("Invalid Mark. Please try again!");
            //}
            //else // Mark is valid
            //{
            //    // Convert mark to a grade
            //    if ((mark >= 90) && (mark <= 100))
            //    {
            //        grade = 'A';
            //    }
            //    else if ((mark >= 75) && (mark <= 89))
            //    {
            //        grade = 'B';
            //    }
            //    else if ((mark >= 65) && (mark <= 74))
            //    {
            //        grade = 'C';
            //    }
            //    else if ((mark >= 50) && (mark <= 64))
            //    {
            //        grade = 'D';
            //    }
            //    else
            //    {
            //        grade = 'F';
            //    }

            //    Console.WriteLine($"Your {mark} mark is equivalent to a {grade} grade.");
            //}


            if ((mark >= 0) && (mark <= 100)) // valid mark
            {
                // convert mark to grade
                if ((mark >= 90) && (mark <= 100))
                {
                    grade = 'A';
                }
                else if ((mark >= 75) && (mark <= 89))
                {
                    grade = 'B';
                }
                else if ((mark >= 65) && (mark <= 74))
                {
                    grade = 'C';
                }
                else if ((mark >= 50) && (mark <= 64))
                {
                    grade = 'D';
                }
                else
                {
                    grade = 'F';
                }

                Console.WriteLine($"Your {mark} mark is equivalent to a {grade} grade.");
            }
            else
            {
                // display error message
                Console.WriteLine("Invalid Mark. Please try again!");
            }

            
        }
    }
}
```