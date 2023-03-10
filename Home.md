Create a C# console program to convert a C# object definition to the Typescript counterpart. 
An example of the C# object definition as a string input to your code: 
 
“public class Flight 
{ 
       public string Carrier { get; set; } 
       public List<Route> Routes { get; set; } 
       public int FlightNumber { get; set; } 
       public long? AgentId { get; set; } 
       public class Route 
       { 
              public string Origin { get; set; } 
              public string Destination { get; set; } 
               public int FlightDuration { get; set; } 
       } 
}” 
 
The definition of the same object in Typescript as the string output of your code: 
 
“export interface Flight { 
carrier: string; 
flightNumber: int; 
agentId: int; 
routes: Route[]; 
} 
export interface Route { 
origin: string; 
destination: string; 
suburb: string; 
flightDuration: number; 
}” 

1. A class property can only be a string, an int, a long, a nullable of these types, a list of these 
types, or a nested class consisting of these data types. 
2. All class members are public. 
3. Only one level of class nesting is allowed. 
4. The definition of the nested class is always at the end of the definition of the parent class. 
5. No empty lines are presented in the class definition. 
6. Be mindful of the spaces on the given input string as it might affect your output
