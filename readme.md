 using System;
 
 public class Task3
 {
  public static void Main(string[] args)
  {
  // Declare and initialize the array
  int[] numbers = { 3, 7, 12, 19, 21, 25, 30 };
 
  // Ask the user for input
  Console.Write("Enter a number to search for: ");
  string input = Console.ReadLine();
 
  // Try to parse the input as an integer
  if (int.TryParse(input, out int searchNumber))
  {
  // Use a for loop to go through the array elements
  for (int i = 0; i < numbers.Length; i++)
  {
  // Compare the user input to each element in the array
  if (numbers[i] == searchNumber)
  {
  // If a match is found:
  Console.WriteLine("Number found at position " + i + "!");
 
  // Use the break statement to stop the loop immediately
  break;
  }
  // If the loop completes with no match, print "Number not found in the list."
  if (i == numbers.Length - 1)
  {
  Console.WriteLine("Number not found in the list.");
  }
  }
  }
  else
  {
  Console.WriteLine("Invalid input. Please enter a valid integer.");
  }
 
  // Keep the console window open until a key is pressed
  Console.ReadKey();
  }
 }
