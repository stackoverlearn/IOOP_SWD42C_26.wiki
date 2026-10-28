```C#
namespace Example2
{
    internal class Program
    {
        static void Main(string[] args)
        {
            string[] carsArray = new string[4];

            List<string> carsList = new List<string>();

            carsArray[0] = ("some car");
            carsList.Add("Ferrari");
            carsList.Add("Lambo");
            carsList.Add("Corvette");
            carsList.Add("Bugatti");

            Console.WriteLine();
            Console.WriteLine("Traversing a Generic List with for loop");
            for (int i = 0; i < carsList.Count; i++)
            {
                Console.WriteLine($"Car {i + 1}: {carsList[i]}");
            }

            Console.WriteLine();
            Console.WriteLine("Loop Generic List with a foreach loop");
            foreach (string car in carsList)
            {
                Console.WriteLine(car);
            }

            Console.WriteLine() ;
            // Add another "Lambo" to the list
            Console.WriteLine("Adding another Lambo to the garage");
            carsList.Add("Lambo");
            Console.WriteLine("Remove first occurance of 'Lambo' from carsList");
            
            carsList.Remove("Lambo"); // Remove only first occurance!!
            
            Console.WriteLine("Final List:");
            foreach (string car in carsList)
            {
                Console.WriteLine(car);
            }
        }
    }
}
 
```