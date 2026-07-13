# hospital-coding
1 year project

#include<stdio.h>
#define max 100
void registerPatient();
void searchPatient();
void updatePatient();
void displaypatient();
void deletepatient();

struct patient
{
int patient_id;
char patient_name[50];
int patient_weight;
int patient_age;
char patient_problem[150];
char patient_addres[150];
};
struct patient p[max];
int count =0;
int main(){
int choice=0;
while(choice!=6){
printf("1.registerpatient\n");
printf("2.searchpatient\n");
printf("3.updatePatient\n");
printf("4.displaypatient\n");
printf("5.deletepatient\n");
printf("Enter Your Choice\n");
scanf("%d", &choice);
switch(choice)
{
case 1:
registerPatient();
break;
case 2:
searchPatient();
break;
case 3:
updatePatient();
break;
case 4:
displaypatient();
break;
case 5:
deletepatient();
break;
default:
printf("invalidchoice");
}
}
}
void registerPatient(){
printf("enter the patient_id");
scanf("%d",&p[count].patient_id);
printf("enter the patient_name");
scanf("%s",p[count].patient_name);
printf("enter the patient_weigth");
scanf("%d",&p[count].patient_weight);
printf("enterthe patient_age");
scanf("%d",&p[count].patient_age);
printf("enter the patient_problem");
scanf("%s",p[count].patient_problem);
printf("enter the address");
scanf("%s",p[count].patient_addres);
count++;
 printf("\nPatient Registered Successfully.\n");
}
void searchPatient()
{
int id,i,found=0;
printf("Enter Patient ID to Search: ");
scanf("%d", &id);
for(i = 0; i < count; i++)
{
if(p[i].patient_id == id){
printf("the patient avallable");
printf("ID: %d\n", p[i].patient_id);
printf("Name: %s\n", p[i].patient_name);
printf("Weight: %d\n", p[i].patient_weight);
printf("Age: %d\n", p[i].patient_age);
printf("Problem: %s\n", p[i].patient_problem);
printf("Addres: %s\n", p[i].patient_addres);
found = 1;
        }
}
if(found==0){
printf("the patirnt is not avalable");
}
}
void updatePatient()
{
int id,i,found=0;
printf("\nEnter Patient ID to Search: ");
scanf("%d", &id);
for(i = 0; i < count; i++)
{
if(p[i].patient_id == id){
printf("the detial of the patient");
printf("Enter New Weight: ");
scanf("%d", &p[i].patient_weight);
printf("Enter New Age: ");
scanf("%d", &p[i].patient_age);
printf("Enter New Problem: ");
scanf("%s", p[i].patient_problem);
printf("Enter New Addres: ");
scanf("%s", p[i].patient_addres);
printf("Patient Updated Successfully");
}
if(found == 0){
printf("PatientNotFound");
}
}
}
void displaypatient()
{
int id, i,found=0;
printf("Enter Patient id to Search");
scanf("%d", &id);
for(i = 0; i < count; i++)
{
if(p[i].patient_id == id){
printf("the detial of the patient");
printf("ID  : %d\n", p[i].patient_id);
printf("Name   : %s\n", p[i].patient_name);
printf("Weight : %d\n", p[i].patient_weight);
printf("Age    : %d\n", p[i].patient_age);
printf("Problem: %s\n", p[i].patient_problem);
printf("Addres: %s\n", p[i].patient_addres);

        }
}
if(found==0){
printf("patient not avalable");
}

}
void deletepatient()
{
int id,j,i;
printf("Enter Patient id to Search");
scanf("%d", &id);
for(i = 0; i<count; i++)
{
if(p[i].patient_id == id){
for(j = i;j<count-1; j++)
{
p[j] = p[j+1];
}
count--;
printf("Patient Deleted Successfully.\n");
return ;
}
}
}
