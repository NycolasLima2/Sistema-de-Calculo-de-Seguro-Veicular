# Sistema-de-Calculo-de-Seguro-Veicular



#include <stdio.h>
#include <stdlib.h>

int main()
{
  //Valor base
  //categoria do veiculo
  //perfil do condutor
  //cobertura de escolha
    int Tv, VB, id, eix, eixo;
    float e = 0,adC = 0, ADI = 0, custoC = 0, valorT;
    char a;
    do{
        printf("Selecione o tipo do veiculo:\n");
        printf("1. Passeio\n2. Carga Pesada\n3. Caminhonete\n4. Motocicleta (<1000cc)\n5. Motocicleta (1000cc+)\n");
        printf("Opcao: ");
        if(scanf("%d",&Tv)!=1){
            while(getchar()!= '\n');//limpar o erro se o usuario digitar letra
        }
        if(Tv < 1 || Tv > 5){
            printf("[ERRO] Opcao invalida! Tente novamente.\n");
        }
    }while(Tv < 1 || Tv > 5);
    if (Tv >= 4){
        VB = 1200.00; //motos
        if (Tv == 4 )adC = VB * 0.80;
        else adC = VB * 0.90;
    }else {
    VB = 1000.00;
        if (Tv == 1) adC = VB * 0.10;
            else if (Tv == 2) adC = VB * 0.20;
            else adC = VB * 0.33;
    }
        do{
        printf("Selecione a idade do condutor:\n");
        printf(")> ");
        if(scanf("%d",&id)!=1){
            while(getchar()!= '\n');//limpar o erro se o usuario digitar letra
        }
        if(id < 18 || id > 39){
            printf("[ERRO] Opcao invalida! Tente novamente.\n");
        }
    }while(id < 18 || id > 39);
    if (id >= 18 && id <25){
    ADI = VB * 0.15;
    } else if (id >= 25 && id <30) {
    ADI = VB * 0.10;
    } else ADI = VB * 0.05;
    if (Tv == 5){
     do{
        printf("Selecione os planos de cobertura:\n");
        printf("1. basico\n2.parcial\n3. completo\n");
        printf("Opcao: ");
        if(scanf("%d",&eix)!=1){
            while(getchar()!= '\n');//limpar o erro se o usuario digitar letra
        }
        if(eix < 1 || eix > 3){
            printf("[ERRO] Opcao invalida! Tente novamente.\n");
        }
    }while(eix < 1 || eix > 3);
      if (eix == 1){
      custoC = VB * 0.10;
      }else if (eix == 2) custoC = VB * 0.20 ;
       else custoC = VB * 2;
    }
    if (Tv == 4){
     do{
        printf("Selecione os planos de cobertura:\n");
        printf("1. basico\n2.parcial\n3. completo\n");
        printf("Opcao: ");
        if(scanf("%d",&eix)!=1){
            while(getchar()!= '\n');//limpar o erro se o usuario digitar letra
        }
        if(eix < 1 || eix > 3){
            printf("[ERRO] Opcao invalida! Tente novamente.\n");
        }
    }while(eix < 1 || eix > 3);
      if (eix == 1){
      custoC = VB - (VB * 0.05);
      }else if (eix == 2) custoC = VB * 0.15 ;
       else custoC = VB * 0.80;
    }
    if (Tv == 3){
     do{
        printf("Selecione os planos de cobertura:\n");
        printf("1. basico\n2.parcial\n3. completo\n");
        printf("Opcao: ");
        if(scanf("%d",&eix)!=1){
            while(getchar()!= '\n');//limpar o erro se o usuario digitar letra
        }
        if(eix < 1 || eix > 3){
            printf("[ERRO] Opcao invalida! Tente novamente.\n");
        }
    }while(eix < 1 || eix > 3);

    printf("\ninsira o valor dos eixos:\n)");
    scanf("%d", &eixo);
      if (eix == 1){
      custoC = VB * 0.03;
      }else if (eix == 2) custoC = VB * 0.05 ;
       else custoC = VB * (0.10 * eixo);
    }
    if (Tv == 2){
     do{
        printf("Selecione os planos de cobertura:\n");
        printf("1. basico\n2.parcial\n3. completo\n");
        printf("Opcao: ");
        if(scanf("%d",&eix)!=1){
            while(getchar()!= '\n');//limpar o erro se o usuario digitar letra
        }
        if(eix < 1 || eix > 3){
            printf("[ERRO] Opcao invalida! Tente novamente.\n");
        }
    }while(eix < 1 || eix > 3);

    printf("\ninsira o valor dos eixos:\n)");
    scanf("%d", &eixo);

      if (eix == 1){
      custoC = VB * 0.03;
      }else if (eix == 2) custoC = VB * 0.05 ;
       else custoC = VB * (0.10 * eixo);
    }
    if (Tv == 1){
     do{
        printf("Selecione os planos de cobertura:\n");
        printf("1. basico\n2.parcial\n3. completo\n");
        printf("Opcao: ");
        if(scanf("%d",&eix)!=1){
            while(getchar()!= '\n');//limpar o erro se o usuario digitar letra
        }
        if(eix < 1 || eix > 3){
            printf("[ERRO] Opcao invalida! Tente novamente.\n");
        }
    }while(eix < 1 || eix > 3);
      if (eix == 1){
      custoC = VB * 0.02;
      }else if (eix == 2) custoC = VB * 0.02 ;
       else custoC = VB * 0.10;
    }

valorT = VB + adC + ADI + custoC;
printf("Valor Base: %d\n", VB);
printf("Valor do Adicional de Categoria: %.2f\n", adC);
printf("Valor do Adicional de Idade: %d\n", id);
printf("Valor da Cobertura do Plano: %d\n", eix);
printf("Valor Total Final da Apólice: %.2f\n", valorT);





}
