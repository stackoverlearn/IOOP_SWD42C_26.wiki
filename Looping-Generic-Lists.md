```C#
namespace Example3
{
    internal class Program
    {
        static void Main(string[] args)
        {
            /**
             * 
             * Create a Generic List called studentList with the following data:
             * 
             * Paul
             * abcdef
             * Jane
             * abcdef
             * John
             * abcdef
             * Mary
             * 
             * First display the list as shown above. Then create a 
             * loop that will remove all occurances of "abcdef". Finally,
             * use a loop to display the clean list as follows:
             * The clean list is:
             * Paul
             * Jane
             * John
             * Mary
             * 
             * 
             */

            List<string> studentsList = new List<string>();

            studentsList.Add("Paul");
            studentsList.Add("abcdef");
            studentsList.Add("Jane");
            studentsList.Add("abcdef");
            studentsList.Add("John");
            studentsList.Add("abcdef");
            studentsList.Add("Mary");

            for (int i = 0; i < studentsList.Count; i++)
            {
                Console.WriteLine(studentsList[i]);
            }

            Console.WriteLine();
            Console.WriteLine("Clean list from 'abcdef'");
            string badString = "abcdef";
            for (int i = 0; i < studentsList.Count; i++)
            {
                if (studentsList[i] == badString)
                {
                    // Remove the badString
                    Console.WriteLine($"Removing {studentsList[i]}...");
                    studentsList.RemoveAt(i); // RemoveAt removes the current element from a list
                }
            }

            // Display final list
            Console.WriteLine();
            Console.WriteLine("Final clean list");
            for (int i = 0; i < studentsList.Count; i++)
            {     
                    Console.WriteLine(studentsList[i]);
            }

        }
    }
}
 
 
```