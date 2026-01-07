# Lab5_AcademicStaffSystem
using System;
using System.Collections.Generic;

namespace AcademicStaffSystem
{
    // Base Class
    public class Staff
    {
        public string Name { get; set; }
        public string Department { get; set; }
        public double BaseSalary { get; set; }

        public Staff(string name, string department, double baseSalary)
        {
            Name = name;
            Department = department;
            BaseSalary = baseSalary;
        }

        public virtual double CalculateSalary()
        {
            return BaseSalary;
        }
    }

    // Derived Class: Lecturer
    public class Lecturer : Staff
    {
        public Lecturer(string name, string department, double baseSalary) 
            : base(name, department, baseSalary) { }

        public override double CalculateSalary()
        {
            // Base Salary + 20%
            return BaseSalary * 1.20;
        }
    }

    // Derived Class: Administrator
    public class Administrator : Staff
    {
        public Administrator(string name, string department, double baseSalary) 
            : base(name, department, baseSalary) { }

        public override double CalculateSalary()
        {
            // Base Salary + 300
            return BaseSalary + 300;
        }
    }

    class Program
    {
        static void Main(string[] args)
        {
            // Initialize Staff List
            List<Staff> staffList = new List<Staff>
            {
                new Lecturer("Lina", "CS", 1000),
                new Lecturer("Omar", "SE", 1200),
                new Administrator("Ahmad", "IT", 900),
                new Administrator("Sara", "HR", 950)
            };

            // Print each staff member's salary
            foreach (var s in staffList)
            {
                PrintStaff(s);
            }

            Console.ReadKey();
        }

        static void PrintStaff(Staff s)
        {
            Console.WriteLine($"{s.Name} ({s.Department}) => Total Salary: {s.CalculateSalary()}");
        }
    }
}
