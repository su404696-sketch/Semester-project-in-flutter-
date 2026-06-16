# Semester-project-in-flutter-
Project semester flutter 
import 'package:flutter/material.dart';



void main() {

  runApp(const MyApp());

}



class MyApp extends StatelessWidget {

  const MyApp({super.key});



  @override

  Widget build(BuildContext context) {

    return MaterialApp(

      debugShowCheckedModeBanner: false,

      title: 'Semester Project',

      theme: ThemeData(

        primarySwatch: Colors.blue,

      ),

      home: const HomeScreen(),

    );

  }

}



class HomeScreen extends StatelessWidget {

  const HomeScreen({super.key});



  @override

  Widget build(BuildContext context) {

    return Scaffold(

      appBar: AppBar(

        title: const Text("Student Profile"),

      ),

      body: Center(

        child: Padding(

          padding: const EdgeInsets.all(20),

          child: Column(

            mainAxisAlignment: MainAxisAlignment.center,

            children: [

              const Text(

                "Welcome to Semester Project",

                style: TextStyle(

                  fontSize: 24,

                  fontWeight: FontWeight.bold,

                ),

              ),

              const SizedBox(height: 20),



              const Text("Name: Shakir Ullah"),

              const Text("Registration No: 98"),

              const Text("University: FATA University"),



              const SizedBox(height: 20),



              ElevatedButton(

                child: const Text("Personal Information"),

                onPressed: () {

                  Navigator.push(

                    context,

                    MaterialPageRoute(

                      builder: (context) => const PersonalInfoScreen(),

                    ),

                  );

                },

              ),

            ],

          ),

        ),

      ),

    );

  }

}



class PersonalInfoScreen extends StatelessWidget {

  const PersonalInfoScreen({super.key});



  @override

  Widget build(BuildContext context) {

    return Scaffold(

      appBar: AppBar(

        title: const Text("Personal Information"),

      ),

      body: Padding(

        padding: const EdgeInsets.all(20),

        child: Column(

          crossAxisAlignment: CrossAxisAlignment.start,

          children: [

            const Text(

              "Student Details",

              style: TextStyle(

                fontSize: 22,

                fontWeight: FontWeight.bold,

              ),

            ),



            const SizedBox(height: 20),



            const Text("Name: Shakir Ullah"),

            const SizedBox(height: 10),



            const Text("Father Name: Alam Zeb"),

            const SizedBox(height: 10),



            const Text("Registration No: 98"),

            const SizedBox(height: 10),



            const Text("Roll No: 49"),

            const SizedBox(height: 10),



            const Text("Section: A"),

            const SizedBox(height: 10),



            const Text("University: FATA University"),



            const SizedBox(height: 30),



            ElevatedButton(

              child: const Text("Academic Details"),

              onPressed: () {

                Navigator.push(

                  context,

                  MaterialPageRoute(

                    builder: (context) => const AcademicScreen(),

                  ),

                );

              },

            ),

          ],

        ),

      ),

    );

  }

}



class AcademicScreen extends StatelessWidget {

  const AcademicScreen({super.key});



  @override

  Widget build(BuildContext context) {

    return Scaffold(

      appBar: AppBar(

        title: const Text("Academic Details"),

      ),

      body: Padding(

        padding: const EdgeInsets.all(20),

        child: Column(

          crossAxisAlignment: CrossAxisAlignment.start,

          children: const [

            Text(

              "Academic Information",

              style: TextStyle(

                fontSize: 22,

                fontWeight: FontWeight.bold,

              ),

            ),



            SizedBox(height: 20),



            Text("University: FATA University"),

            SizedBox(height: 10),



            Text("Department: Computer Science"),

            SizedBox(height: 10),



            Text("Semester: 6th Semester"),

            SizedBox(height: 10),



            Text("Section: A"),

            SizedBox(height: 10),



            Text("Course: Mobile Application Development"),

          ],

        ),

      ),

    );

  }

}
