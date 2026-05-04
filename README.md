# 🧱 Object Oriented TypeScript – সম্পূর্ণ বিস্তারিত গাইড

> **ফরম্যাট:** প্রতিটি টপিক → বাংলা ব্যাখ্যা → ইংরেজি উদাহরণ → কেন ব্যবহার করবেন

---

## 📋 সূচিপত্র

1. [Class & Object](#1-class--object)
2. [Constructor & this](#2-constructor--this)
3. [Access Modifiers](#3-access-modifiers)
4. [Encapsulation & Getters/Setters](#4-encapsulation--getterssetters)
5. [Inheritance](#5-inheritance)
6. [Polymorphism](#6-polymorphism)
7. [Abstract Class](#7-abstract-class)
8. [Interface](#8-interface)
9. [Static Members](#9-static-members)
10. [Generics in Classes](#10-generics-in-classes)
11. [Mixins & Composition](#11-mixins--composition)
12. [Decorators](#12-decorators)

---

## 1. Class & Object

### 🔵 বাংলা ব্যাখ্যা

ক্লাস হলো একটি **Blueprint বা ছাঁচ**, আর Object হলো সেই ছাঁচ থেকে তৈরি আসল জিনিস। যেমন "গাড়ির ডিজাইন" হলো Class, আর "আপনার নিজের গাড়ি" হলো Object। ক্লাসে থাকে:
- **Properties** – ডেটা (name, email, balance)
- **Methods** – কাজ করার ফাংশন (addBalance, getInfo)

### 💻 Industry Example (E-Commerce System)

```typescript
// 🏪 E-Commerce System – User Class
class User {
  name: string;
  email: string;
  balance: number;

  constructor(name: string, email: string) {
    this.name = name;
    this.email = email;
    this.balance = 0;
  }

  addBalance(amount: number): void {
    this.balance += amount;
    console.log(`${this.name} এর ব্যালেন্স: ${this.balance} টাকা`);
  }

  getInfo(): string {
    return `${this.name} | ${this.email} | ৳${this.balance}`;
  }
}

// Object তৈরি করা
const rahim = new User("রহিম", "rahim@email.com");
const karim = new User("করিম", "karim@email.com");

rahim.addBalance(500);   // রহিম এর ব্যালেন্স: 500 টাকা
karim.addBalance(1000);  // করিম এর ব্যালেন্স: 1000 টাকা
console.log(rahim.getInfo()); // রহিম | rahim@email.com | ৳500
```

### ✅ কেন ব্যবহার করবেন

কোড পুনরায় ব্যবহার করা যায়। একটি `User` ক্লাস থেকে লাখো user object তৈরি করা সম্ভব – প্রতিবার নতুন করে লিখতে হয় না।

---

## 2. Constructor & this

### 🔵 বাংলা ব্যাখ্যা

`constructor` হলো একটি বিশেষ method যেটি Object তৈরির সাথে সাথে **automatically** চলে। এটি Object-এর initial data সেট করে।

- `this` keyword দিয়ে **বর্তমান object**-কে বোঝানো হয়
- Constructor-এ default values ও overloading সম্ভব
- Database connection, validation – সব constructor-এই করা যায়

### 💻 Industry Example (Hotel Booking System)

```typescript
// 🏨 Hotel Booking System
class Booking {
  bookingId: string;
  guestName: string;
  roomType: string;
  nights: number;
  totalPrice: number;
  status: string;

  constructor(
    guestName: string,
    roomType: string = "Standard",  // default value
    nights: number = 1
  ) {
    this.bookingId = "BK-" + Date.now();
    this.guestName = guestName;
    this.roomType = roomType;
    this.nights = nights;
    this.totalPrice = this.calcPrice(); // this দিয়ে নিজের method call
    this.status = "Pending";
  }

  private calcPrice(): number {
    const rates: Record<string, number> = {
      Standard: 2000,
      Deluxe: 3500,
      Suite: 6000,
    };
    return (rates[this.roomType] || 2000) * this.nights;
  }

  getSummary(): string {
    return `[${this.bookingId}] ${this.guestName} | ${this.roomType} x${this.nights} | ৳${this.totalPrice}`;
  }
}

const b1 = new Booking("Alice", "Suite", 3);
console.log(b1.getSummary()); // [BK-...] Alice | Suite x3 | ৳18000

const b2 = new Booking("Bob"); // default values ব্যবহার
console.log(b2.totalPrice);   // 2000
```

### ✅ কেন ব্যবহার করবেন

প্রতিটি object তৈরি হওয়ার সময় নিজেই configure হয়ে যায়। `bookingId` automatic generate হয়, `totalPrice` নিজেই calculate হয় – আলাদাভাবে call করতে হয় না।

---

## 3. Access Modifiers

### 🔵 বাংলা ব্যাখ্যা

Access Modifiers দিয়ে ঠিক করা হয় কোন property বা method কোথা থেকে access করা যাবে।

| Modifier | কোথা থেকে access |
|----------|-----------------|
| `public` | সব জায়গা থেকে (default) |
| `private` | শুধু class-এর ভেতর থেকে |
| `protected` | class এবং তার subclass থেকে |
| `readonly` | শুধু পড়া যাবে, পরিবর্তন করা যাবে না |

### 💻 Industry Example (Banking System)

```typescript
// 🏦 Banking System
class BankAccount {
  readonly accountId: string;           // পরিবর্তন করা যাবে না
  public holderName: string;            // সবাই access করতে পারবে
  private balance: number;              // শুধু class-এর ভেতরে
  protected transactionHistory: string[] = []; // subclass-ও পাবে

  constructor(id: string, name: string, initial: number) {
    this.accountId = id;
    this.holderName = name;
    this.balance = initial;
  }

  public deposit(amount: number): void {
    if (amount <= 0) throw new Error("Invalid amount");
    this.balance += amount;
    this.transactionHistory.push(`+${amount}`);
  }

  public withdraw(amount: number): void {
    if (amount > this.balance) throw new Error("Insufficient funds");
    this.balance -= amount;
    this.transactionHistory.push(`-${amount}`);
  }

  public getBalance(): number {
    return this.balance; // controlled access to private data
  }
}

const acc = new BankAccount("ACC001", "রহিম", 5000);
acc.deposit(2000);
console.log(acc.getBalance());  // 7000
console.log(acc.holderName);    // রহিম ✅
// acc.balance = 9999;          // ❌ Error! private
// acc.accountId = "HACK";      // ❌ Error! readonly
```

### ✅ কেন ব্যবহার করবেন

ব্যাংকের account balance সরাসরি পরিবর্তন করা যাবে না – শুধু নির্দিষ্ট method দিয়ে। এই নিরাপত্তা নিশ্চিত করে access modifiers। Bug কমে, security বাড়ে।

---

## 4. Encapsulation & Getters/Setters

### 🔵 বাংলা ব্যাখ্যা

Encapsulation মানে ডেটা লুকিয়ে রাখা এবং নিয়ন্ত্রিতভাবে access দেওয়া।

- **Getter** – `get` keyword দিয়ে, property-র মতো পড়া যায়
- **Setter** – `set` keyword দিয়ে, মাঝখানে validation করা সম্ভব
- TypeScript-এ `get`/`set` দিয়ে elegant API তৈরি হয়

### 💻 Industry Example (Product Inventory System)

```typescript
// 🛒 Product Inventory System
class Product {
  private _name: string;
  private _price: number;
  private _stock: number;
  private _discount: number = 0;

  constructor(name: string, price: number, stock: number) {
    this._name = name;
    this._price = price;
    this._stock = stock;
  }

  // Getter – property-র মতো পড়া যায়
  get price(): number {
    return this._price;
  }

  // Setter – validation সহ
  set price(value: number) {
    if (value < 0) throw new Error("Price cannot be negative!");
    this._price = value;
  }

  get stock(): number {
    return this._stock;
  }

  set stock(qty: number) {
    if (qty < 0) throw new Error("Stock can't be negative");
    this._stock = qty;
  }

  set discount(pct: number) {
    if (pct < 0 || pct > 100) throw new Error("Invalid discount");
    this._discount = pct;
  }

  // Computed getter
  get finalPrice(): number {
    return this._price * (1 - this._discount / 100);
  }

  get displayInfo(): string {
    return `${this._name} | ৳${this.finalPrice} | Stock: ${this._stock}`;
  }
}

const p = new Product("iPhone 15", 120000, 50);
p.price = 115000;        // setter চলে
p.discount = 10;         // 10% ছাড়
console.log(p.finalPrice);    // 103500
console.log(p.displayInfo);  // iPhone 15 | ৳103500 | Stock: 50
// p.price = -500;       // ❌ Error thrown!
```

### ✅ কেন ব্যবহার করবেন

Product-এর price সরাসরি negative করা যাবে না। Setter-এ validation রাখলে bug আসার আগেই ধরা পড়ে। এটাই production-grade code-এর মূল ভিত্তি।

---

## 5. Inheritance

### 🔵 বাংলা ব্যাখ্যা

Inheritance (উত্তরাধিকার) মানে একটি class আরেকটি class-এর সব properties ও methods পেয়ে যায়।

- **Parent / Base class** → Child / Derived class
- `extends` keyword দিয়ে inherit করা হয়
- `super()` দিয়ে parent-এর constructor call করতে হয়
- Child নিজের নতুন behavior যোগ করতে পারে

### 💻 Industry Example (HR Management System)

```typescript
// 👔 HR Management System
class Employee {
  constructor(
    public name: string,
    public id: string,
    protected baseSalary: number,
    public department: string
  ) {}

  getInfo(): string {
    return `${this.name} (ID: ${this.id}) | Dept: ${this.department}`;
  }

  calculateSalary(): number {
    return this.baseSalary;
  }

  generatePayslip(): void {
    console.log(`--- Payslip for ${this.name} ---`);
    console.log(`Salary: ৳${this.calculateSalary()}`);
  }
}

class Manager extends Employee {
  constructor(
    name: string, id: string, salary: number,
    private teamSize: number
  ) {
    super(name, id, salary, "Management");
  }

  calculateSalary(): number {
    return this.baseSalary + (this.teamSize * 500); // team bonus
  }

  conductMeeting(): void {
    console.log(`${this.name} is conducting meeting for ${this.teamSize} members`);
  }
}

class Developer extends Employee {
  constructor(
    name: string, id: string, salary: number,
    private techStack: string
  ) {
    super(name, id, salary, "Engineering");
  }

  calculateSalary(): number {
    const techBonus = this.techStack === "AI" ? 10000 : 5000;
    return this.baseSalary + techBonus;
  }
}

class Intern extends Employee {
  constructor(name: string, id: string) {
    super(name, id, 15000, "Trainee");
  }
  // baseSalary fixed, no override needed
}

const mgr = new Manager("Sara", "M01", 80000, 10);
const dev = new Developer("Karim", "D01", 70000, "AI");
const intern = new Intern("Rafi", "I01");

console.log(mgr.calculateSalary());  // 85000
console.log(dev.calculateSalary());  // 80000
console.log(intern.calculateSalary()); // 15000
```

### ✅ কেন ব্যবহার করবেন

`Employee` ক্লাস একবার লিখলে `Manager`, `Developer`, `Designer` – সবাই reuse করতে পারে। Code duplicate হয় না, পরিবর্তন করলে সবখানে একসাথে apply হয়।

---

## 6. Polymorphism

### 🔵 বাংলা ব্যাখ্যা

Polymorphism মানে **"একই নামের method আলাদা আলাদা class-এ আলাদাভাবে কাজ করে"**।

- `area()` method → Circle-এ πr², Rectangle-এ l×w
- একই function call – ভিন্ন behavior
- **Method Overriding** দিয়ে এটি implement হয়
- Runtime-এ সঠিক method নির্বাচিত হয়

### 💻 Industry Example (Payment Gateway System)

```typescript
// 💳 Payment Gateway System
abstract class Payment {
  abstract pay(amount: number): string;
  abstract getMethodName(): string;

  // Template method – সব child-এ common
  processPayment(amount: number): void {
    console.log(`\n🔄 Processing via ${this.getMethodName()}...`);
    const result = this.pay(amount); // polymorphism!
    console.log(`✅ ${result}`);
    console.log(`📧 Receipt sent.`);
  }
}

class BkashPayment extends Payment {
  getMethodName(): string { return "Bkash"; }
  pay(amount: number): string {
    return `৳${amount} sent via Bkash 01XXXXXXXXX`;
  }
}

class CardPayment extends Payment {
  getMethodName(): string { return "Visa Card"; }
  pay(amount: number): string {
    return `৳${amount} charged to VISA ****4242`;
  }
}

class NagadPayment extends Payment {
  getMethodName(): string { return "Nagad"; }
  pay(amount: number): string {
    return `৳${amount} transferred via Nagad`;
  }
}

class CryptoPayment extends Payment {
  getMethodName(): string { return "Crypto (USDT)"; }
  pay(amount: number): string {
    const usd = (amount / 110).toFixed(2);
    return `$${usd} USDT transferred to wallet`;
  }
}

// একই code – ভিন্ন behavior
const methods: Payment[] = [
  new BkashPayment(),
  new CardPayment(),
  new NagadPayment(),
  new CryptoPayment(),
];

methods.forEach(m => m.processPayment(1000));
```

### ✅ কেন ব্যবহার করবেন

Payment system-এ Bkash, Nagad, Card – সবার `pay()` method আলাদা কিন্তু একই interface দিয়ে call করা যায়। নতুন payment method যোগ করতে পুরনো code ছুঁতে হয় না।

---

## 7. Abstract Class

### 🔵 বাংলা ব্যাখ্যা

Abstract class হলো এমন একটি class যেটি **সরাসরি instantiate করা যায় না** (`new` দিয়ে তৈরি করা যায় না)। এটি শুধু অন্য class-এর জন্য template হিসেবে কাজ করে।

- `abstract` keyword দিয়ে declare করা হয়
- Abstract method শুধু signature থাকে, body থাকে না
- Child class-কে অবশ্যই সব abstract method implement করতে হবে
- Common method সরাসরি implement করা যায়

### 💻 Industry Example (Delivery Service System)

```typescript
// 📦 Delivery Service System
abstract class DeliveryService {
  // Child-কে অবশ্যই implement করতে হবে
  abstract calculateCost(distance: number, weight: number): number;
  abstract estimateTime(distance: number): string;
  abstract getVehicleType(): string;

  // Common method – সব child পাবে
  generateInvoice(distance: number, weight: number): void {
    const cost = this.calculateCost(distance, weight);
    const time = this.estimateTime(distance);
    console.log(`
    ===== Delivery Invoice =====
    Vehicle  : ${this.getVehicleType()}
    Distance : ${distance} km
    Weight   : ${weight} kg
    Cost     : ৳${cost}
    ETA      : ${time}
    ============================`);
  }

  isEligible(weight: number): boolean {
    return weight < this.getMaxWeight();
  }

  protected abstract getMaxWeight(): number;
}

class MotorbikeDelivery extends DeliveryService {
  calculateCost(distance: number, weight: number): number {
    return distance * 10 + weight * 5;
  }
  estimateTime(distance: number): string {
    return `${Math.ceil(distance / 30)} hours`;
  }
  getVehicleType(): string { return "🏍️ Motorbike"; }
  protected getMaxWeight(): number { return 5; }
}

class TruckDelivery extends DeliveryService {
  calculateCost(distance: number, weight: number): number {
    return distance * 20 + weight * 8;
  }
  estimateTime(distance: number): string {
    return `${Math.ceil(distance / 60)} hours`;
  }
  getVehicleType(): string { return "🚛 Truck"; }
  protected getMaxWeight(): number { return 1000; }
}

class DroneDelivery extends DeliveryService {
  calculateCost(distance: number, weight: number): number {
    return distance * 25 + weight * 20;
  }
  estimateTime(distance: number): string {
    return `${Math.ceil(distance / 80)} hours`;
  }
  getVehicleType(): string { return "🚁 Drone"; }
  protected getMaxWeight(): number { return 2; }
}

const bike = new MotorbikeDelivery();
bike.generateInvoice(15, 2); // ৳160 | 1 hour

// new DeliveryService(); // ❌ Cannot instantiate abstract class
```

### ✅ কেন ব্যবহার করবেন

সব delivery service-কে বাধ্য করা হয় `calculateCost()` ও `estimateTime()` implement করতে – কিন্তু `generateInvoice()` common থাকে। Contract enforce হয়, কিছু বাদ দেওয়ার উপায় নেই।

---

## 8. Interface

### 🔵 বাংলা ব্যাখ্যা

Interface হলো একটি **pure contract** – এটি শুধু বলে "এই class-এ কী কী থাকতে হবে" কিন্তু কীভাবে করতে হবে বলে না।

- একটি class একসাথে **multiple interface** implement করতে পারে
- Interface দিয়ে Interface extend করা যায়
- `type` vs `interface` – extend করতে হলে interface ভালো
- TypeScript-এ API type, function signature define করতে ব্যাপকভাবে ব্যবহৃত

### 💻 Industry Example (Authentication System)

```typescript
// 🔐 Authentication System
interface IUser {
  id: string;
  email: string;
  role: "admin" | "user" | "moderator";
  getProfile(): object;
}

interface IAuthProvider {
  login(email: string, password: string): Promise<IUser>;
  logout(userId: string): void;
  isLoggedIn(userId: string): boolean;
  refreshToken(userId: string): string;
}

interface ILogger {
  log(message: string, level?: "info" | "warn" | "error"): void;
}

// Interface extending interface
interface IAdminAuth extends IAuthProvider {
  banUser(userId: string): void;
  getAllSessions(): string[];
}

// Multiple interfaces implement করা
class JWTAuthService implements IAdminAuth, ILogger {
  private sessions = new Map<string, { user: IUser; token: string }>();

  async login(email: string, password: string): Promise<IUser> {
    this.log(`Login attempt: ${email}`);
    // validate credentials...
    const user: IUser = {
      id: "U-" + Date.now(),
      email,
      role: "user",
      getProfile: () => ({ email, role: "user" }),
    };
    const token = `jwt_${Math.random().toString(36)}`;
    this.sessions.set(user.id, { user, token });
    return user;
  }

  logout(userId: string): void {
    this.sessions.delete(userId);
    this.log(`User ${userId} logged out`, "info");
  }

  isLoggedIn(userId: string): boolean {
    return this.sessions.has(userId);
  }

  refreshToken(userId: string): string {
    const newToken = `jwt_${Math.random().toString(36)}`;
    const session = this.sessions.get(userId);
    if (session) session.token = newToken;
    return newToken;
  }

  banUser(userId: string): void {
    this.sessions.delete(userId);
    this.log(`User ${userId} banned`, "warn");
  }

  getAllSessions(): string[] {
    return [...this.sessions.keys()];
  }

  log(message: string, level: "info" | "warn" | "error" = "info"): void {
    console.log(`[${level.toUpperCase()}] ${message}`);
  }
}
```

### ✅ কেন ব্যবহার করবেন

API response type, function parameter type – সব জায়গায় interface ব্যবহার হয়। Team-এ কাজ করলে everyone একই contract follow করে, bug কমে, IDE auto-complete কাজ করে।

---

## 9. Static Members

### 🔵 বাংলা ব্যাখ্যা

Static properties ও methods **class-এর সাথে থাকে, কোনো নির্দিষ্ট object-এর সাথে নয়**।

- `new` না করেই `ClassName.method()` দিয়ে call করা যায়
- সব instances একই static data share করে
- **Singleton pattern**, utility functions, shared counter-এ ব্যবহার হয়
- `static` keyword দিয়ে declare করা হয়

### 💻 Industry Example (App Config & Analytics)

```typescript
// 📊 App Config Manager (Singleton Pattern)
class AppConfig {
  private static instance: AppConfig;
  private static requestCount = 0;
  private static activeUsers = new Set<string>();
  private static errorLog: string[] = [];

  private config: Record<string, string> = {
    apiUrl: "https://api.example.com",
    currency: "BDT",
    version: "2.1.0",
    maxRetry: "3",
  };

  // Private constructor – বাইরে থেকে new করা যাবে না
  private constructor() {}

  // Singleton getInstance
  static getInstance(): AppConfig {
    if (!AppConfig.instance) {
      AppConfig.instance = new AppConfig();
      console.log("AppConfig initialized");
    }
    return AppConfig.instance;
  }

  // Static utility methods
  static trackRequest(userId: string): void {
    AppConfig.requestCount++;
    AppConfig.activeUsers.add(userId);
  }

  static logError(error: string): void {
    AppConfig.errorLog.push(`[${new Date().toISOString()}] ${error}`);
  }

  static getStats(): object {
    return {
      totalRequests: AppConfig.requestCount,
      activeUsers: AppConfig.activeUsers.size,
      errors: AppConfig.errorLog.length,
    };
  }

  // Instance method
  get(key: string): string {
    return this.config[key] || "";
  }

  set(key: string, value: string): void {
    this.config[key] = value;
  }
}

// Static method – object ছাড়াই call
AppConfig.trackRequest("user_123");
AppConfig.trackRequest("user_456");
AppConfig.trackRequest("user_123"); // duplicate, Set ignore করবে
AppConfig.logError("DB connection timeout");

console.log(AppConfig.getStats());
// { totalRequests: 3, activeUsers: 2, errors: 1 }

// Singleton – সব জায়গায় same instance
const cfg1 = AppConfig.getInstance();
const cfg2 = AppConfig.getInstance();
console.log(cfg1 === cfg2); // true – একই instance!
console.log(cfg1.get("currency")); // BDT
```

### ✅ কেন ব্যবহার করবেন

Database connection pool, configuration manager, global counter – এগুলো সবার জন্য একই। Static ব্যবহার করলে memory waste হয় না, সবাই একই instance share করে।

---

## 10. Generics in Classes

### 🔵 বাংলা ব্যাখ্যা

Generics দিয়ে **type-safe কিন্তু flexible** code লেখা যায়।

- `<T>` হলো একটি placeholder – use করার সময় real type দিয়ে replace হয়
- একই class দিয়ে `number`, `string`, `object` – যেকোনো type handle করা যায়
- Type safety বজায় থাকে, `any` ব্যবহারের প্রয়োজন নেই
- **Repository pattern**, API response handler, Cache – সর্বত্র ব্যবহার

### 💻 Industry Example (Generic Repository Pattern)

```typescript
// 🗄️ Generic Repository Pattern
interface Entity {
  id: string;
  createdAt?: Date;
}

class Repository<T extends Entity> {
  private items: Map<string, T> = new Map();

  save(item: T): T {
    if (!item.createdAt) item.createdAt = new Date();
    this.items.set(item.id, item);
    return item;
  }

  findById(id: string): T | undefined {
    return this.items.get(id);
  }

  findAll(): T[] {
    return [...this.items.values()];
  }

  findWhere(predicate: (item: T) => boolean): T[] {
    return this.findAll().filter(predicate);
  }

  update(id: string, partial: Partial<T>): T | undefined {
    const existing = this.items.get(id);
    if (!existing) return undefined;
    const updated = { ...existing, ...partial };
    this.items.set(id, updated);
    return updated;
  }

  delete(id: string): boolean {
    return this.items.delete(id);
  }

  count(): number {
    return this.items.size;
  }
}

// User Repository
interface IUser extends Entity {
  name: string;
  email: string;
  role: string;
}

// Product Repository
interface IProduct extends Entity {
  name: string;
  price: number;
  category: string;
}

// একই Repository class – ভিন্ন type-এর জন্য
const userRepo = new Repository<IUser>();
const productRepo = new Repository<IProduct>();

userRepo.save({ id: "1", name: "রহিম", email: "r@e.com", role: "admin" });
userRepo.save({ id: "2", name: "করিম", email: "k@e.com", role: "user" });

productRepo.save({ id: "p1", name: "iPhone 15", price: 120000, category: "Electronics" });
productRepo.save({ id: "p2", name: "Samsung TV", price: 85000, category: "Electronics" });

// Type-safe queries
const admins = userRepo.findWhere(u => u.role === "admin");
const expensive = productRepo.findWhere(p => p.price > 100000);

console.log(admins.length);    // 1
console.log(expensive.length); // 1
console.log(userRepo.count()); // 2
```

### ✅ কেন ব্যবহার করবেন

একই `Repository` code দিয়ে `UserRepository`, `ProductRepository`, `OrderRepository` – সব বানানো যায়। Code duplicate হয় না, type safety থাকে, `any` ব্যবহার করতে হয় না।

---

## 11. Mixins & Composition

### 🔵 বাংলা ব্যাখ্যা

Mixin হলো multiple inheritance-এর একটি বিকল্প। TypeScript-এ একটি class শুধু একটি class extend করতে পারে, কিন্তু Mixin দিয়ে **multiple class-এর behavior একসাথে combine** করা যায়।

- "Composition over inheritance" principle
- Reusable behavior module তৈরি করা যায়
- Logging, Timestamping, Validation – common behavior যেকোনো class-এ যোগ করা যায়

### 💻 Industry Example (Mixin Pattern)

```typescript
// 🔧 Mixin Pattern
type Constructor<T = {}> = new (...args: any[]) => T;

// ⏰ Timestamp Mixin
function Timestamped<TBase extends Constructor>(Base: TBase) {
  return class extends Base {
    createdAt = new Date();
    updatedAt = new Date();

    touch(): void {
      this.updatedAt = new Date();
    }

    getAge(): number {
      return Date.now() - this.createdAt.getTime();
    }
  };
}

// 🔄 Activatable Mixin
function Activatable<TBase extends Constructor>(Base: TBase) {
  return class extends Base {
    isActive = false;

    activate(): void {
      this.isActive = true;
      console.log("Activated!");
    }

    deactivate(): void {
      this.isActive = false;
      console.log("Deactivated!");
    }

    toggle(): void {
      this.isActive = !this.isActive;
    }
  };
}

// 📝 Serializable Mixin
function Serializable<TBase extends Constructor>(Base: TBase) {
  return class extends Base {
    serialize(): string {
      return JSON.stringify(this);
    }

    toObject(): Record<string, any> {
      return JSON.parse(JSON.stringify(this));
    }
  };
}

// Base Classes
class BlogPost {
  constructor(public title: string, public content: string, public author: string) {}
}

class UserAccount {
  constructor(public username: string, public email: string) {}
}

// Mixins apply করা
const EnhancedPost = Serializable(Timestamped(Activatable(BlogPost)));
const EnhancedUser = Serializable(Timestamped(UserAccount));

const post = new EnhancedPost("OOP Guide", "TypeScript OOP...", "Karim");
post.activate();           // Activated!
post.touch();              // updatedAt update হবে
console.log(post.isActive);       // true
console.log(post.serialize());    // JSON string
console.log(post.createdAt);      // Date object

const user = new EnhancedUser("rahim99", "rahim@email.com");
console.log(user.toObject()); // plain object
```

### ✅ কেন ব্যবহার করবেন

`Logging`, `Timestamping`, `Serialization` – এই common behaviors যেকোনো class-এ mixin দিয়ে যোগ করা যায় inheritance ছাড়াই। Code flexible ও reusable হয়।

---

## 12. Decorators

### 🔵 বাংলা ব্যাখ্যা

Decorator হলো একটি special function যেটি class, method, property, বা parameter-এ **meta-programming** করতে দেয়।

- `@` চিহ্ন দিয়ে apply করা হয়
- `tsconfig.json`-এ `"experimentalDecorators": true` করতে হবে
- Angular, NestJS Framework-এ ব্যাপকভাবে ব্যবহার হয়
- Logging, Validation, Authorization, Caching – সব decorator দিয়ে করা সম্ভব

### 💻 Industry Example (Service Decorators)

```typescript
// 🎨 Decorator Pattern
// tsconfig.json: { "experimentalDecorators": true }

// 📋 Method Logger Decorator
function Log(target: any, key: string, descriptor: PropertyDescriptor): PropertyDescriptor {
  const original = descriptor.value;
  descriptor.value = function (...args: any[]) {
    console.log(`[LOG] ${key}() called with:`, args);
    const start = Date.now();
    const result = original.apply(this, args);
    console.log(`[LOG] ${key}() returned:`, result, `(${Date.now() - start}ms)`);
    return result;
  };
  return descriptor;
}

// ✅ Validation Decorator
function ValidatePositive(target: any, key: string, descriptor: PropertyDescriptor): PropertyDescriptor {
  const original = descriptor.value;
  descriptor.value = function (...args: any[]) {
    if (args.some(arg => typeof arg === "number" && arg <= 0)) {
      throw new Error(`[VALIDATE] ${key}() requires positive numbers`);
    }
    return original.apply(this, args);
  };
  return descriptor;
}

// 🔒 Class Decorator – Singleton
function Singleton<T extends { new (...args: any[]): {} }>(constructor: T) {
  let instance: T;
  return class extends constructor {
    constructor(...args: any[]) {
      if (instance) return instance;
      super(...args);
      instance = this as unknown as T;
    }
  };
}

// 📌 Property Decorator
function Required(target: any, key: string): void {
  let value: any;
  Object.defineProperty(target, key, {
    get: () => value,
    set: (newVal) => {
      if (!newVal) throw new Error(`${key} is required`);
      value = newVal;
    },
  });
}

@Singleton
class OrderService {
  @Required
  serviceName: string = "OrderService v2.0";

  @Log
  @ValidatePositive
  createOrder(userId: string, amount: number): string {
    return `ORDER-${userId}-${Date.now()}-৳${amount}`;
  }

  @Log
  cancelOrder(orderId: string): boolean {
    console.log(`Cancelling ${orderId}...`);
    return true;
  }

  @Log
  @ValidatePositive
  refund(orderId: string, amount: number): string {
    return `REFUND-${orderId}-৳${amount}`;
  }
}

const svc1 = new OrderService();
const svc2 = new OrderService();
console.log(svc1 === svc2); // true (Singleton)

svc1.createOrder("U123", 5000);
// [LOG] createOrder() called with: ["U123", 5000]
// [LOG] createOrder() returned: "ORDER-U123-...-৳5000" (0ms)

// svc1.createOrder("U456", -100); // ❌ Validation Error!
```

### ✅ কেন ব্যবহার করবেন

একটি `@Log` decorator সব method-এ automatically logging করবে। `@ValidatePositive` input validation করবে। Business logic ও cross-cutting concerns আলাদা থাকে – code clean ও maintainable হয়।

---

## 🎯 সারসংক্ষেপ

| Concept | মূল কাজ | Real-world Use |
|---------|---------|----------------|
| **Class & Object** | Blueprint থেকে instance | User, Product, Order |
| **Constructor** | Auto-initialization | Default values, DB setup |
| **Access Modifiers** | Data protection | Bank balance, passwords |
| **Encapsulation** | Controlled data access | Price validation |
| **Inheritance** | Code reuse | Employee → Manager |
| **Polymorphism** | Same interface, diff behavior | Payment methods |
| **Abstract Class** | Enforce contract + common code | Delivery services |
| **Interface** | Pure contract | API types, multiple impl |
| **Static Members** | Shared state, Singleton | Config, Analytics |
| **Generics** | Type-safe flexibility | Repository pattern |
| **Mixins** | Multiple behavior composition | Logging, Timestamping |
| **Decorators** | Meta-programming | NestJS, Angular |

---
