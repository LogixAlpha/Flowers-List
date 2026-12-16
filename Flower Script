#include <stdio.h>

typedef struct {
    char nom[50];
    char couleur[50];
    int petale;
    int climat;
}fleurs;
int main(){
    fleurs fleur[50];
    int n;
    printf("Donner le nombre de fleurs:");
    scanf("%d",&n);
    for (int i = 0 ; i< n ; i++){
        printf("Donner le nom de fleur %d:",i+1);
        scanf("%s",fleur[i].nom);
        printf("Donner la couleur de fleur %d:",i+1);
        scanf("%s",fleur[i].couleur);
        printf("Donner le nombre de petales de fleur %d:",i+1);
        scanf("%d",&fleur[i].petale);
        printf("Adapte au froid? [1=oui ,0=non]:");
        scanf("%d",&fleur[i].climat);
    }
    for (int i =0;i<n;i++){
        printf("Fleur %d : \n"
            "Nom : %s \n"
            "Couleur : %s \n"
            "Nombre de petales : %d \n"
            "Adapte au froid : %s \n"
            ,i+1,fleur[i].nom,fleur[i].couleur,fleur[i].petale,(fleur[i].climat)? "oui" : "non");

    }
    int pos;
    printf("La position:");
    scanf("%d",&pos);
    for (int i = n ; i>pos-1;i--){
        fleur[i] = fleur[i-1];
    }
    printf("Donner le nom de nouvelle fleur:");
    scanf("%s",fleur[pos-1].nom);
    printf("Donner la couleur de nouvelle fleur:");
    scanf("%s",fleur[pos-1].couleur);
    printf("Donner le nombre de petales de fleur :");
    scanf("%d",&fleur[pos-1].petale);
    printf("Adapte au froid? [1=oui ,0=non]:");
    scanf("%d",&fleur[pos-1].climat);
    n++;
    for (int i =0;i<n;i++){
        printf("Fleur %d : \n"
            "Nom : %s \n"
            "Couleur : %s \n"
            "Nombre de petales : %d \n"
            "Adapte au froid : %d \n"
            ,i+1,fleur[i].nom,fleur[i].couleur,fleur[i].petale,fleur[i].climat);

    }

    return 0;
}
