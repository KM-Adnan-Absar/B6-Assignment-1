প্রশ্ন ১: Interface এবং Type-এর মধ্যে পার্থক্য কী?

TypeScript-এ interface এবং type দুটোই অবজেক্টের টাইপ ডিফাইন করার জন্য ব্যবহার করা হয়। তবে এগুলোর মধ্যে কিছু পার্থক্য আছে।

Extending / Merging:

interface একাধিকবার ডিফাইন করলে স্বয়ংক্রিয়ভাবে মার্জ হয়।

type একবার ডিফাইন করা হলে পুনরায় ডিফাইন করলে এরর দেয়।

Complexity:

type দিয়ে আপনি ইউনিয়ন (Union), টুপল (Tuple), বা কমপ্লেক্স টাইপ তৈরি করতে পারেন।

interface সাধারণত অবজেক্ট বা ক্লাসের কাঠামো ব্যাখ্যা করার জন্য বেশি ব্যবহার হয়।

Example:
interface Person {
  name: string;
  age: number;
}

type Employee = {
  name: string;
  age: number;
  role: string;
};

প্রশ্ন ২: keyof কীওয়ার্ডের ব্যবহার

TypeScript-এ keyof ব্যবহার করে আমরা কোন অবজেক্টের সব প্রপার্টির কী গুলো টাইপ হিসেবে নিতে পারি।

Example:

type Person = {
  name: string;
  age: number;
};

type PersonKeys = keyof Person;  
