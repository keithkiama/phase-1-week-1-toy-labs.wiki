# Welcome to the phase-1-week-1-toy-labs wiki!
# This is the net salary calculator code.

//This script calculates Calculate the payee (i.e. Tax), NHIF Deductions, NSSF Deductions, gross salary, and net salary. 
function kraCalculations(){
// calculating gross salary by adding the salary, commissions and allowances  
//the gross salary is recorded early 
salary = 0;
commission = 0;
allowances = 0;
const grossSalary = salary + commission + allowances//calculates the gross salary    
    console.log(`Your gross salary = ${grossSalary}`);


//The percentage is for both monthly and annual pay
let payAsYouEarn; //this value is not constant
    payeePercentage = 0; //the percentage to be deducted from the gross salary
    payAsYouEarn = grossSalary  * payeePercentage // calculating PAYE to be deducted from the gross salary
    if (grossSalary <= 288000 && grossSalary > 0) {
        payAsYouEarn = grossSalary * payeePercentage;
    }

    else if (grossSalary > 288001 && grossSalary <= 388000) {
        payAsYouEarn = grossSalary * payeePercentage;
    }

    else if (grossSalary > 388000) {
        payAsYouEarn = grossSalary * payeePercentage;
    }
    console.log(`Your payee = ${payAsYouEarn}`);


let nhif;//this value is not constant in respect of the gross salary
    if (grossSalary < 6000 && grossSalary > 0) {
         nhif = 150;
    }
    else if(grossSalary >= 6000 && grossSalary <= 7999) {
         nhif = 300;
    }

    else if(grossSalary >= 8000 && grossSalary <= 11999) {
         nhif = 400;
    }

    else if(grossSalary >= 12000 && grossSalary <= 14999) {
        nhif = 500;
    }

    else if(grossSalary >= 15000 && grossSalary <= 19999) {
        nhif = 600;
    }

    else if(grossSalary >= 20000 && grossSalary <= 24999) {
        nhif = 750;
    }

    else if(grossSalary >= 25000 && grossSalary <= 29999) {
        nhif = 850;
    }

    else if(grossSalary >= 30000 && grossSalary <= 34999) {
         nhif = 900;
    }

    else if(grossSalary >= 35000 && grossSalary <= 39999) {
         nhif = 950;
    }

    else if(grossSalary >= 40000 && grossSalary <= 44999) {
         nhif = 1000;
    }

    else if(grossSalary >= 45000 && grossSalary <= 49999) {
        nhif = 1100;
    }

    else if(grossSalary >= 50000 && grossSalary <= 59999) {
         nhif = 1200;
    }
    else if(grossSalary >= 60000 && grossSalary <= 69999) {
         nhif = 1300;
    }

    else if(grossSalary >= 70000 && grossSalary <= 79999) {
         nhif = 1400;
    }

    else if(grossSalary >= 80000 && grossSalary <= 89999) {
         nhif = 1500;
    }

    else if(grossSalary >= 90000 && grossSalary <= 99999) {
         nhif = 1600;
    }

    else if(grossSalary >= 100000) {
         nhif = 1700;
    }
    console.log(`Your nhif deduction = ${nhif}`);


//the maximum value is recorded yearly
let nssf; //this value is not constant
    nssfPercentage = 0; //this value is not constant in respect of the gross salary
    nssf = grossSalary * nssfPercentage; 
    if (nssf > 4800){
        nssf = 4800;
    }
    console.log(`Your nssf deductions = ${nssf}`);
    

const totalDeductions = payAsYouEarn + nhif + nssf ;// calculates total deductions which comprise of the NSSF,payee and nhif
    console.log(`Your total deductions = ${totalDeductions}`);

const netSalary = grossSalary - totalDeductions; //calculates the net salary
    console.log(`Your net salary = ${netSalary}`);
    
}  
return(kraCalculations())//all the console logs will be output

#  This is the code used for the student grade calculator

//This script calculates the speed of a vehicle and gives an output
function speedCalculator(){
    const speedLimit = 70;//assigning the speed limit
    let speed = 0;//Input the speed of the vehicle
    if(speed < speedLimit){
        return("Ok")
    }

    else if (speed > speedLimit) {
        let speedDifference = speed - speedLimit;//calculating the difference of the speed limit and the speed of the vehicle
        let demeritPoints = (speedDifference / 5);//dividing the speed difference by 5 because demerit points are added every 5km/h
        return(`This drivers's total demerit points are = ${demeritPoints}`)
    }
}
console.log(speedCalculator())

# This is the code used for the student grade calculator

//This script calculates the student grade and outputs the grade of a student in respect of the total grade achievable
const maximumGrade = 100;//The maximum grade achievable is 100
function gradeCalculator(){
    let grade = 0;//Input the grade of the student
    //calculates the student grade
    const studentGrade = (grade / maximumGrade) * 100
    if(studentGrade === 79){
        return (`A`)
    }

    else if(studentGrade < 79 && studentGrade >= 60){
        return(`B-`)
    }
    
    else if(studentGrade <= 59 && studentGrade >= 49){
        return(`C-`)
    }

    else if(studentGrade <= 49 && studentGrade >= 40){
        return(`D-`)
    }

    else if(studentGrade < 40){
        return(`E-`)
    }
}
console.log(gradeCalculator())




