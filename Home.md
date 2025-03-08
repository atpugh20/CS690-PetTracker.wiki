# Scenario

### A Day in the Life of Clara

Morning

> Clara pours food into her cat’s bowl and realizes it’s running low. “Didn’t I just buy this a couple of weeks ago?” she wonders. She tries to recall the last time she went to the pet store but can’t remember.

Late Morning

> While brushing her dog, Max, Clara notices he’s due for a grooming appointment soon. She checks her calendar but realizes she forgot to schedule it. “I need a way to track these appointments better,” she thinks.

Lunch

> During lunch, Clara chats with her friend Sarah, who mentions her dog’s recent vet visit. “How do you keep track of Max’s vaccinations?” Sarah asks. Clara admits she struggles to remember which shots he’s had and when the next ones are due.

Afternoon

> Later, Clara gets a reminder from her phone to give her cat her monthly flea treatment. She scrambles to find the medication in her pantry. “If I had an organized system for all of this, it would save so much stress,” she mutters.

Evening

> At the end of the day, Clara reflects on how much she loves her pets but feels overwhelmed by the details of their care. “If I could track their appointments, supplies, and medical records, I’d feel so much more in control,” she resolves.

# Business Requirement

We create a software that helps the user to keep track of their pet's appointments, supplies, and medical records.

# Use Cases

### UC1: Create account

Functional Requirements
* [FR1: User shall select "Create Account"](https://github.com/atpugh20/CS690-PetTracker/issues/1)
* [FR2: User shall enter the data related to the new account](https://github.com/atpugh20/CS690-PetTracker/issues/2)
* [FR3: The data for the account will be username and password](https://github.com/atpugh20/CS690-PetTracker/issues/3)
* [FR4: The system will save the data gathered into a text file](https://github.com/atpugh20/CS690-PetTracker/issues/4)

Nonfunctional Requirements
* [NFR1: The system will require a user to log into an account to access the data](https://github.com/atpugh20/CS690-PetTracker/issues/5)
* [NFR2: Creating an account should be simple and take no longer than one minute](https://github.com/atpugh20/CS690-PetTracker/issues/6)
* [NFR3: Each username must be unique](https://github.com/atpugh20/CS690-PetTracker/issues/7)

### UC2: Add a pet

Functional Requirements
* [FR5: User shall log in to the system](https://github.com/atpugh20/CS690-PetTracker/issues/8)
* [FR6: User shall select "Add a Pet"](https://github.com/atpugh20/CS690-PetTracker/issues/9)
* [FR7: User shall enter the data about the pet](https://github.com/atpugh20/CS690-PetTracker/issues/10)
* [FR8: The data for the pet will be name, breed, sex, date of birth](https://github.com/atpugh20/CS690-PetTracker/issues/11)
* [FR4: The system will save the data gathered into a text file](https://github.com/atpugh20/CS690-PetTracker/issues/4)

Nonfunctional Requirements
* [NFR4: Data added should only be accessible to authorized users](https://github.com/atpugh20/CS690-PetTracker/issues/12)
* [NFR5: The pet data should be available for the appointment, supply, and medical record data sets](https://github.com/atpugh20/CS690-PetTracker/issues/13)
* [NFR6: Users should be able to add multiple pets without affecting system performance](https://github.com/atpugh20/CS690-PetTracker/issues/14)

### UC3: Check upcoming important events

Functional Requirements
* [FR5: User shall log in to the system](https://github.com/atpugh20/CS690-PetTracker/issues/8)
* [FR9: User can view next month of events in system](https://github.com/atpugh20/CS690-PetTracker/issues/15)
* [FR10: User can choose to view more events](https://github.com/atpugh20/CS690-PetTracker/issues/16)
* [FR11: User can edit / delete events](https://github.com/atpugh20/CS690-PetTracker/issues/17)
* [FR4: The system will save the data gathered into a text file](https://github.com/atpugh20/CS690-PetTracker/issues/4)

Nonfunctional Requirements
* [NFR7: The events should provide as much useful information as possible while retaining readability](https://github.com/atpugh20/CS690-PetTracker/issues/18)
* [NFR8: System should display upcoming events within 1 second of user request](https://github.com/atpugh20/CS690-PetTracker/issues/19)

### UC4: Log the pet's appointments

Functional Requirements
* [FR5: User shall log in to the system](https://github.com/atpugh20/CS690-PetTracker/issues/8)
* [FR12: User shall select "Add Appointment"](https://github.com/atpugh20/CS690-PetTracker/issues/20)
* [FR13: User shall enter the data about the appointments](https://github.com/atpugh20/CS690-PetTracker/issues/21)
* [FR14: The data for the appointments will be the pet, date, location, and description](https://github.com/atpugh20/CS690-PetTracker/issues/22)
* [FR4: The system will save the data gathered into a text file](https://github.com/atpugh20/CS690-PetTracker/issues/4)

Nonfunctional Requirements
* [NFR4: Data added should only be accessible to authorized users](https://github.com/atpugh20/CS690-PetTracker/issues/12)
* [NFR9: The system should allow for unlimited appointments per pet](https://github.com/atpugh20/CS690-PetTracker/issues/23)
* [NFR10: The system should allow for multiple appointments per day](https://github.com/atpugh20/CS690-PetTracker/issues/24)

### UC5: Log the pet's supplies

Functional Requirements
* [FR5: User shall log in to the system](https://github.com/atpugh20/CS690-PetTracker/issues/8)
* [FR15: User shall select "Add Supply"](https://github.com/atpugh20/CS690-PetTracker/issues/25)
* [FR16: User shall enter the data related to the supply](https://github.com/atpugh20/CS690-PetTracker/issues/26)
* [FR17: The data for the supply will be the name, the pet, unit of measurement, the total amount, the rate given, the amount per rate, the purpose for, and the location](https://github.com/atpugh20/CS690-PetTracker/issues/27)
* [FR4: The system will save the data gathered into a text file](https://github.com/atpugh20/CS690-PetTracker/issues/4)

Nonfunctional Requirements
* [NFR4: Data added should only be accessible to authorized users](https://github.com/atpugh20/CS690-PetTracker/issues/12)
* [NFR11: The location of the supply should be short and detailed, to ensure easy access](https://github.com/atpugh20/CS690-PetTracker/issues/28)

### UC6: Log the pet's medical records

Functional Requirements
* [FR5: User shall log in to the system](https://github.com/atpugh20/CS690-PetTracker/issues/8)
* [FR18: User shall select "Add Medical Record"](https://github.com/atpugh20/CS690-PetTracker/issues/29)
* [FR19: User shall enter the data related to the medical records](https://github.com/atpugh20/CS690-PetTracker/issues/30)
* [FR20: The data for the medical records will be the vaccination, pet, first given, rate of vaccination](https://github.com/atpugh20/CS690-PetTracker/issues/31)
* [FR4: The system will save the data gathered into a text file](https://github.com/atpugh20/CS690-PetTracker/issues/4)

Nonfunctional Requirements
* [NFR4: Data added should only be accessible to authorized users](https://github.com/atpugh20/CS690-PetTracker/issues/12)
* [NFR12: Retrieving medical records should not take longer than 2 seconds](https://github.com/atpugh20/CS690-PetTracker/issues/32)
* [NFR13: Data should be stored accurately without duplication or loss](https://github.com/atpugh20/CS690-PetTracker/issues/33)

# Constraints
* Must use .NET Version 8
* Must produce a console project for the user interface

