Welcome to the json-schema wiki!
 
# Nuget Package for njsonshcema
install nuget package 
![njsonschema](https://cloud.githubusercontent.com/assets/330383/23565482/c61b7158-001b-11e7-9a1a-1259b179b963.PNG)

## Schema Creation
You can generate json schema out of C# class. 

In my example I have person class and I want to create json schema for this class.
Below is my test case for that.

```c#
public class Person
    {
        public string Name { get; set; }
        public int Age { get; set; }
        public Address Address { get; set; }
    }
 public class Address
    {
        public List<AddressLine> AddressLines { get; set; }
    }
public class AddressLine
    {
        public string Line { get; set; }
    }
```

![generate schema](https://cloud.githubusercontent.com/assets/330383/23569964/1e6a1f6c-0030-11e7-8464-e9f2bd6d2fbc.png)

## Schema Validation
Now if you have any json then you can validate if it is valid Person Class json or not.

I validated with correct person json below

![validate correct person](https://cloud.githubusercontent.com/assets/330383/23569963/1e665bac-0030-11e7-895d-7c6e90581e20.png)


Then I validated wrong person json , I put Age as string value and validation failed.

![wrong person json](https://cloud.githubusercontent.com/assets/330383/23569965/1e6950d2-0030-11e7-8c5a-0a007deea39e.png)


# Nuget for code generation

I can generate Typescript classes out of C# class for that we have to install code generation related packages.
install code generation nuget package.

![](https://cloud.githubusercontent.com/assets/330383/23565769/ee4df79e-001c-11e7-99b1-bc1c3d64a385.PNG)

Now You can write below code to get typescript class from c# person class.
```c#
 [Fact]
        public void I_Can_Generate_Typescript_Person()
        {
           
            var schema = GetPersonJsonSchema();

            var generator = new TypeScriptGenerator(schema);
            
            var code = generator.GenerateFile();
            
            Assert.NotNull(code);

            var type = generator.GenerateType("person");

             Assert.NotNull(type);
        }
```






# github location 
  "https://github.com/NJsonSchema/NJsonSchema"

