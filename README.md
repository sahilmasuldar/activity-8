#include <stdio.h>
int main(){
    FILE *fp;
    int choice;
    char filename[]= "Attack On Titan";
    char text[200];
    char ch;
    
   while (1){
    printf("\n Command Menu");
    printf("\n 1.Write to Attack On Titan (fprintf)");
    printf("\n 2.Read from Attack On Titan (fscanf)");
    printf("\n 3.Display Attack On Titan (fgetc - char by char)");
    printf("\n 4.Exit");
    printf("\n Enter your choice:");
    scanf("%d", &choice);
    
  switch (choice){   
     case 1:
      fp = fopen(filename, "w");
        if (fp==NULL){
            printf("Error opening file!\n");
            break;
        }
      printf("Enter text to write:");
        getchar();// clear input buffer
        fgets(text, 200, stdin);
        fprintf(fp, "%s", text);
        
  fclose(fp);
        printf("Data written to Attack On Titan\n");
        break;
        
   case 2:
        fp = fopen(filename, "r");
        if (fp == NULL){
            printf("Attack On Titan not found!\n");
            break;
        }
        
   printf("\n Reading using fscanf\n");
        while(fscanf(fp, "%199[^\n]\n", text) != EOF){
            printf("%s\n", text);
        }
         
   fclose(fp);
        break;
        
        
 case 3:
         fp = fopen(filename, "r");
         if (fp == NULL){
             printf("Attack On Titan not found!\n");
             break;
         }
       printf("\n Displaying character by character \n");
       
   while((ch = fgetc(fp)) != EOF)
       {
           putchar(ch);
       }
        fclose(fp);
        break;
        
        
   case 4:
    printf("Exiting\n");
    return 0;
    
  default:
    printf("Invalid choice!\n");
        }
    }
    return 0;
}
