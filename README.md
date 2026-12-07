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
