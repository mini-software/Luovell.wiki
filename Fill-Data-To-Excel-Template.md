

## 1. Basic Fill

Template:  
![image](https://user-images.githubusercontent.com/12729184/114526106-4060e580-9c79-11eb-9407-dfd3082d1605.png)

Result:  
![image](https://user-images.githubusercontent.com/12729184/114530787-dbf45500-9c7d-11eb-9b1d-7b85a0dd4fb4.png)

Code:  
```C#
// 1. By POCO
var value = new
{
    Name = "Jack",
    CreateDate = new DateTime(2021, 01, 01),
    VIP = true,
    Points = 123
};
MiniExcel.SaveAsByTemplate(path, templatePath, value);


// 2. By Dictionary
var value = new Dictionary<string, object>()
{
    ["Name"] = "Jack",
    ["CreateDate"] = new DateTime(2021, 01, 01),
    ["VIP"] = true,
    ["Points"] = 123
};
MiniExcel.SaveAsByTemplate(path, templatePath, value);
```