#include<stdio.h>

#include<stdlib.h>

#include<string.h>

/* Global declarations */

typedef struct NODE{

char PartNo [20];

char PartName[30];

char ModelNo [20];

char Description[50];

struct NODE *Prev;

struct NODE *Next;

} node;

node *Start = NULL; node *New;

/* Function to Create a New Node */

void Create_Node(){

New = (node*)malloc(sizeof(node));

printf("\n\n\tEnter the Details of the Machine Part :-");

printf("\n\n\tPart Number : ");

scanf("%s", New->PartNo);

printf("\n\n\tPart Name :

scanf("%s", New->PartName);

printf("\n\n\tModel Number

scanf("%s", New->ModelNo);

printf("\n\n\tDescription : ");

scanf(" %[^\n]", New->Description);

New->Prev = NULL;

New->Next = NULL;

}

/* Function to Insert at Front */ void Insert_at_Front(){ Create_Node(); if (Start == NULL)
Start = New;

Data Structures Laboratory - 1BCSL306

else{

New->Next = Start;

Start->Prev

Start = New;

= New;

}

printf("\n\n\tPart Added Successfully.. .");

/* Function to Insert at End */

void Insert_at_End(){

node *Temp;

Create_Node();

if(Start == NULL){

Start = New;

elsef

Temp = Start;

while (Temp->Next != NULL)

Temp = Temp->Next;

Temp->Next = New;

New->Prev = Temp;

}

printf("\n\n\tPart Added Successfully.. .");

}

/* Function to Create Part List */

void Create_List(){

int N,i;

Start = NULL;

printf("\n\n\tEnter Number of Parts : ");

scanf("%d",&N);

for(i=0; i<N; i++)

Insert_at_End();

printf("\n\n\tMachine Parts List Created Successfully.. .");

}

/* Function to Display All Parts */

void Display(){

0;

node *Temp;

int Count =

if (Start == NULL){

printf("\n\n\tMachine Parts List is Empty.. .");

return;

}

printf("\n\n\n\tSTART <-->");

Temp = Start;

while (Temp != NULL){

printf("\n\n\t[%s|%s|%s|%s] <-->",

Temp->PartNo,
Temp->PartName,

Temp->ModelNo,

Temp->Description);

Count++;

Temp = Temp->Next;

}

printf(" NULL");

printf("\n\n\tList Contains %d Parts", Count);

}

/* Function to Search Part by Part Number */

void Search_by_PartNo(){

node *Temp;

char SearchNo[20];

if (Start == NULL){

printf("\n\n\tMachine Parts List is Empty.. ."); return;

printf("\n\n\tEnter Part Number to Search : "); scanf("%s", SearchNo);

Temp = Start;

while(Temp != NULL){

if(strcmp(Temp->PartNo, SearchNo) == 0){

printf("\n\n\tPart Found.. .");

printf("\n\n\tPart Number

printf("\n\tPart Name:

printf("\n\tModel Number

printf("\n\tDescription

return;

}

Temp = Temp->Next;

: %s", Temp->PartNo);

%s", Temp->PartName);

%s", Temp->ModelNo);

%s", Temp->Description);

printf("\n\n\tPart Number Not Found.. .");

}

17/29

/* Function to Search Part by Model Number */

void Search by ModelNo(){

node *Temp;

char SearchModel[20];

if (Start == NULL){

printf("\n\n\tMachine Parts List is Empty.. .");

return;

printf("\n\n\tEnter Model Number to Search : ");

scanf("%s", SearchModel);

Temp = Start;

while (Temp != NULL){

if(strcmp(Temp->ModelNo, SearchModel) == 0){

printf("\n\n\tPart Found.. .");

printf("\n\n\tPart Number : %s",Temp->PartNo);
printf("\n\tPart Name

printf("\n\tModel Number

printf("\n\tDescription

return;

Temp = Temp->Next;

Data Structures Laboratory - 1BCSL306

%s", Temp->PartName);

%s", Temp->ModelNo);

%s", Temp->Description);

printf("\n\n\tModel Number Not Found.. .");

}

/* Function to Remove Part by Part Number */

void Delete_by_PartNo(){

node *Temp;

char SearchNo [20];

if(Start == NULL){

printf("\n\n\tMachine Parts List is Empty.. .");

return;

}

printf("\n\n\tEnter Part Number to Remove : "); scanf("%s", SearchNo);

Temp = Start;

while (Temp != NULL) {

if(strcmp(Temp->PartNo, SearchNo) == 0)

break:

Temp = Temp->Next;

}

if(Temp == NULL){

printf("\n\n\tPart Number Not Found. . .");

return;

if(Temp == Start){

Start = Temp->Next;

if (Start != NULL)

Start->Prev = NULL;

}

else{

Temp->Prev->Next = Temp->Next;

if(Temp->Next != NULL)

Temp->Next->Prev = Temp->Prev;

}

printf("\n\n\tPart Number : %s is Removed",

Temp->PartNo);

18/29

free(Temp);

}

/* Function to Remove Part by Model Number */ void Delete_by_ModelNo(){

node *Temp;

char SearchModel[20]; if(Start == NULL) {
printf("\n\n\tMachine Parts List is Empty.. ."); return;

}

printf("\n\n\tEnter Model Number to Remove : "); scanf("%s", SearchModel);

Temp = Start;

while (Temp != NULL){

if(strcmp(Temp->ModelNo, SearchModel) == 0)

break;

Temp = Temp->Next;

if(Temp == NULL){

printf("\n\n\tModel Number Not Found.. ."); return;

}

if(Temp == Start){

Start = Temp->Next;

if(Start != NULL)

Start->Prev = NULL;

else{

Temp->Prev->Next = Temp->Next;

if(Temp->Next != NULL)

Temp->Next->Prev = Temp->Prev;

}

printf("\n\n\tPart with Model Number : %s is Removed", Temp->ModelNo);

free(Temp);

}

/* Function for Delete Operation */

void Delete_Part(){

int Option;

while(1){

printf("\n\n\n\n-----Remove Part Menu-----");

printf("\n\n1->Remove by Part Number");

printf("\n2->Remove by Model Number");

printf("\n3->Return to Main Menu");

printf("\n\n-

printf("\n\n\tEnter Your Option : ");

scanf("%d",&0ption);

switch(Option){

Delete_by_PartNo();

case 1:

break; case 2: Delete_by_ModelNo(); break;

case 3:return; default: printf("\n\n\tInvalid Option. . .");

/* Function for Search Operation */

void Search_Part(){

int Option;

while(1){

printf("\n\n\n\n-----Search Part Menu-----");

printf("\n\n1->Search by Part Number");

printf("\n2->Search by Model Number");

printf("\n3->Return to Main Menu");

printf("\n\n-

printf("\n\n\tEnter Your Option : ");

scanf("%d",&0ption);

switch(Option){

case 1:

Search_by_PartNo();

break;

case 2:

Search_by_ModelNo();

break;

case 3:

return;

default:

printf("\n\n\tInvalid Option. . .");

}

/* Main Function */

int main(){

int Option;

while(1){

printf("\n\n\n\n-----Machine Parts Inventory Menu-----");

printf("\n\n1->Create Part List");

printf("\n2->Add New Part at Beginning");

printf("\n3->Add New Part at End");

printf("\n4->Remove Part");

printf("\n5->Search Part");

printf("\n6->Display All Parts");

printf("\n7->Exit");

printf("\n\n-----

printf("\n\n\tEnter Your Option : ");

scanf("%d",&Option);

switch(Option){

case 1:Create_List(); Display(); break:

case 2:

case 3:

Insert_at_Front();

Display();

break;

Insert_at_End(); Display(); break;

case 4:

case 5:

case 6:

Delete_Part();

Display();

break;

Search_Part(); break;

Display(); break;

case 7:

default:

printf("\n\n\tInvalid Option.. .");

return 0;

}

OUTPUT
