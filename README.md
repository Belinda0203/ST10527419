[LoginTest.java](https://github.com/user-attachments/files/28234731/LoginTest.java)
/*
 * Click nbfs://nbhost/SystemFileSystem/Templates/Licenses/license-default.txt to change this license
 * Click nbfs://nbhost/SystemFileSystem/Templates/Classes/Class.java to edit this template
 */
package com.mycompany.prog2;

import java.util.Scanner;

/**
 *
 * @author user
 */
public class NewClass {
     public String checkUserName(String username){
        if(username.length() >= 5 && username.contains("_")){
            System.out.print("Username succesfully captured");
            
        }else{
            System.out.print("Username is not correctly formated:please ensure the password has an undersore and is no more than five characters");
        }return username;
    }
    public static void main(String[] args) {
     String username;
        Scanner input = new Scanner(System.in);
        System.out.print("Enter username: ");
        username = input.nextLine();
        if(username.length() >= 5 && username.contains("_"))
            
            
        public String checkUserName(String username)
        
        if(username.length() >= 5 && username.contains("_")){
            System.out.print("Username succesfully captured");
            
        }else{
            System.out.print("Username is not correctly formated:please ensure the password has an undersore and is no more than five characters");
        }return username;
            
    public boolean password 
     String password;
    System.out.print("Enter password ");
    password = input.nextLine();
    if(password.matches() < 8 return false;
    && password.matches(".*[A-Z].*") 
    && password.matches(".*[0-9].*")
    && password.matches(".*[!@#%^&*].*"))
    {
        System.out.println("Password successfully captured");
    }else{
        System.out.println("Password is not correctly formatted;please ensure that the password contains at least eight characters, a capital letter, a number, and a special character");
    }
    
     String phoneNumber;
         Scanner input = new Scanner;
         System.out.print("Enter phone number ");
         phoneNumber = input.nextLine();
            
        
        public Boolean checkCellNumber(String cellNumber){
           if( phoneNumber.matches("^\\+\\d{1,3}\\d{1,10}$")){
            System.out.print("correct");
        }else{  
               System.out.print("Incorrect");
}
            return cellnumber;
            
            
        }
   }
        public class LoginTest {
             public Boolean checkCellNumber(String cellNumber){
           if( phoneNumber.matches("^\\+\\d{1,3}\\d{1,10}$")){
            System.out.print("correct");
        }else{  
               System.out.print("Incorrect");
}
            return cellnumber;
             
            
            
            
        }
            
        }

 
