const student = { name: "Ali", age: 20, major: "IT", grade: "B" };
console.log(student);

//sushe2aad

const car = { brand: "Toyota", model: "Corolla", color: "Blue", year: 2023 };
console.log(car.brand);
console.log(car.model);

//sushe3aad

const book = {
  title: "The Great Gatsby",
  author: "F. Scott Fitzgerald",
  pages: 180,
  genre: "Fiction"
};
console.log(book["title"]);
console.log(book["author"]);


//sushe4aad

const student1= { name: "Ali", age: 20, major: "Computer Science", grade: "B" };
student.age = 21;
student.grade = "A";
console.log(student);

//sushe5aad

const customer = { name: "Hodan", phone: "0612345678", city: "Mogadishu" };
customer["city"] = "Hargeisa";
console.log(customer);

//sushe6aad

const student2 = { name: "Amina", major: "Data Science" };
student.nationality = "Somali";
student["phoneNumber"] = "0615555555";
console.log(student);

//sushe7aad

const student3 = {
  name: "Ahmed",
  age: 22,
  major: "Information Technology",
  greet() {
    console.log("Hello, my name is " + this.name);
  }
};
student.greet();

//sushe8aad

const bankAccount = {
  holderName: "Mohamed",
  balance: 2500,
  showBalance() {
    console.log(this.holderName + " balance: " + this.balance);
  }
};
bankAccount.showBalance();

//sushe9aad

const product = {
  name: "Laptop",
  price: 750,
  quantity: 10,
  calculateTotal() {
    return this.price * this.quantity;
  }
};
console.log(product.calculateTotal());

//sushe10aad

const employee = {
  name: "Fatima",
  position: "Developer",
  department: "IT",
  salary: 900
};
for (const key in employee) {
  console.log(key + ": " + employee[key]);
}

//sushe11aad

const student4= { name: "Hassan", age: 21, major: "Computer Science", grade: "A" };
console.log(Object.keys(student));

//sushe12aad

const student5 = { name: "Maryan", age: 20, major: "Data Science", grade: "B" };
console.log(Object.values(student));

//sushe13aad

const product2 = { name: "Phone", price: 350, category: "Electronics", stock: 20 };
for (const [key, value] of Object.entries(product)) {
  console.log(key + " = " + value);
}

//sushe14aad

const student6 = {
  name: "Ahmed",
  age: 21,
  major: "Computer Science",
  courses: ["JavaScript", "Python", "SQL"]
};
console.log(student.name);
console.log(student.courses);

//suaashe15aad

const employee1 = {
  name: "Hodan",
  position: "Data Analyst",
  skills: ["Python", "SQL", "Excel", "Power BI"]
};
console.log(employee.name);
console.log(employee.skills);

//sushe16ad

const restaurant = {
  name: "Hodan Restaurant",
  location: "Mogadishu",
  menu: ["Rice", "Pasta", "Chicken", "Fish"]
};
console.log(restaurant.name);
console.log("First:", restaurant.menu[0]);
console.log("Last:", restaurant.menu[restaurant.menu.length - 1]);

//sushe17aad

const student7 = {
  name: "Amina",
  courses: ["Statistics", "Python", "Machine Learning", "Database"]
};
student.courses.push("NLP");
student.courses[3] = "SQL";
console.log(student);

//sushe18aad

const student = {
  name: "Abdullahi",
  address: { city: "Mogadishu", district: "Hodan", street: "Makaar" }
};
console.log(student.name);
console.log(student.address.city);

//sushe19aad

const customer = {
  name: "Khadra",
  account: { accountNumber: "ACC5001", accountType: "Savings", balance: 3200 }
};
console.log(customer.name);
console.log(customer.account.balance);

//sushe20aad

const employee3 = {
  name: "Hassan",
  position: "IT Manager",
  contact: { phone: "0611122334", email: "hassan@company.com" }
};
employee.contact.phone = "0699988776";
console.log(employee.contact);

//sushe21aad

const student8 = {
  name: "Mohamed",
  studentId: "S001",
  courses: ["JavaScript", "Database", "Networking"],
  address: { city: "Mogadishu", district: "Wadajir" }
};
console.log(student.name);
console.log(student.courses[1]);
console.log(student.address.city);

//sushe22aad

const product3 = {
  name: "Laptop",
  price: 900,
  features: ["8GB RAM", "256GB SSD", "Core i5"],
  supplier: { name: "SomTech", country: "Somalia" }
};
console.log(product.name);
console.log(product.features);
console.log(product.supplier.name);

//sushe23aad

function Student9(name, age, major) {
  this.name = name;
  this.age = age;
  this.major = major;
}

const s1 = new Student("Ali", 20, "Computer Science");
const s2 = new Student("Amina", 22, "Data Science");

console.log(s1);
console.log(s2);

//sushe24aad

class Car {
  constructor(brand, year) {
    this.brand = brand;
    this.year = year;
  }

  showInfo() {
    console.log("Brand: " + this.brand + ", Year: " + this.year);
  }
}

const car1 = new Car("Toyota", 2022);
const car2 = new Car("BMW", 2024);

car1.showInfo();
car2.showInfo();

//sushe25aad

const jsonString = '{"name":"Ahmed","age":21,"major":"Computer Science","courses":["JavaScript","Python","SQL"]}';

const obj = JSON.parse(jsonString);
console.log(obj.name);
console.log(obj.courses);

obj.university = "Jamhuriya University";

const newJson = JSON.stringify(obj);
console.log(newJson);
