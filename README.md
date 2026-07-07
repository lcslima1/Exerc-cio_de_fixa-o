Questão 1: Imprimir os 5 primeiros números naturais.
#include <stdio.h>
int main() {
 int i;
 for (i = 1; i <= 5; i++) {
 printf("%d\n", i);
 }
 return 0;
}


Questão 2: Imprimir os 5 primeiros números negativos.
#include <stdio.h>
int main() {
 int i;
 for (i = -1; i >= -5; i--) {
 printf("%d\n", i);
 }
 return 0;
}


Questão 3: Ler dois números e imprimir a soma deles.
#include <stdio.h>
int main() {
 float a, b;
 printf("Digite dois numeros: ");
 scanf("%f %f", &a, &b);
 printf("Soma = %.2f\n", a + b);
 return 0;
}


Questão 4: Ler dois números e imprimir a multiplicação entre eles.
#include <stdio.h>
int main() {
 float a, b;
 printf("Digite dois numeros: ");
 scanf("%f %f", &a, &b);
 printf("Multiplicacao = %.2f\n", a * b);
 return 0;
}


Questão 5: Ler um número e imprimir seu sucessor.
#include <stdio.h>
int main() {
 int n;
 printf("Digite um numero: ");
 scanf("%d", &n);
 printf("Sucessor = %d\n", n + 1);
 return 0;
}


Questão 6: Ler um número e imprimir sua raiz quadrada.
#include <stdio.h>
#include <math.h>
int main() {
 float n;
 printf("Digite um numero: ");
 scanf("%f", &n);
 printf("Raiz quadrada = %.4f\n", sqrt(n));
 return 0;
}


Questão 7: Ler um número e imprimir seu quadrado.
#include <stdio.h>
int main() {
 float n;
 printf("Digite um numero: ");
 scanf("%f", &n);
 printf("Quadrado = %.2f\n", n * n);
 return 0;
}


Questão 8: Ler dois inteiros e imprimir o primeiro elevado ao segundo e vice-versa.
#include <stdio.h>
#include <math.h>
int main() {
 double a, b;
 printf("Digite dois inteiros: ");
 scanf("%lf %lf", &a, &b);
 printf("%.0f ^ %.0f = %.0f\n", a, b, pow(a, b));
 printf("%.0f ^ %.0f = %.0f\n", b, a, pow(b, a));
 return 0;
}


Questão 9: Ler dois inteiros e imprimir o resto da divisão entre eles.
#include <stdio.h>
int main() {
 int a, b;
 printf("Digite dois inteiros: ");
 scanf("%d %d", &a, &b);
 printf("Resto de %d / %d = %d\n", a, b, a % b);
 return 0;
}


Questão 10: Ler dois inteiros e imprimir o quociente da divisão inteira.
#include <stdio.h>
int main() {
 int a, b;
 printf("Digite dois inteiros: ");
 scanf("%d %d", &a, &b);
 printf("Quociente de %d / %d = %d\n", a, b, a / b);
 return 0;
}


Questão 11: Ler 5 valores e contar quantos são negativos, positivos e zero.
#include <stdio.h>
int main() {
 int i, n, pos = 0, neg = 0, zero = 0;
 for (i = 0; i < 5; i++) {
 printf("Digite o valor %d: ", i + 1);
 scanf("%d", &n);
 if (n > 0) pos++;
 else if (n < 0) neg++;
 else zero++;
 }
 printf("Positivos: %d | Negativos: %d | Zeros: %d\n", pos, neg, zero);
 return 0;
}


Questão 12: Ler um número; se for par, imprimir os próximos 10 números pares.
#include <stdio.h>
int main() {
 int n, i, cont = 0;
 printf("Digite um numero: ");
 scanf("%d", &n);
 if (n % 2 == 0) {
 printf("Proximos 10 pares apos %d:\n", n);
 i = n + 2;
 while (cont < 10) {
 printf("%d\n", i);
 i += 2;
 cont++;
 }
 } else {
 printf("O numero nao e par.\n");
 }
 return 0;
}


Questão 13: Ler um número e imprimir 5 sucessores.
#include <stdio.h>
int main() {
 int n, i;
 printf("Digite um numero: ");
 scanf("%d", &n);
 printf("5 sucessores de %d:\n", n);
 for (i = 1; i <= 5; i++) {
 printf("%d\n", n + i);
 }
 return 0;
}


Questão 14: Algoritmo ECO: ler 5 números e imprimir cada um imediatamente.
#include <stdio.h>
int main() {
 int n, i;
 for (i = 0; i < 5; i++) {
 printf("Digite um numero: ");
 scanf("%d", &n);
 printf("ECO: %d\n", n);
 }
 return 0;
}


Questão 15: Calcular e imprimir a média aritmética de 5 notas.
#include <stdio.h>
int main() {
 float soma = 0, nota;
 int i;
 for (i = 0; i < 5; i++) {
 printf("Digite a nota %d: ", i + 1);
 scanf("%f", &nota);
 soma += nota;
 }
 printf("Media = %.2f\n", soma / 5.0);
 return 0;
}


Questão 16: Ler a idade de três indivíduos e imprimir a média de idade.
#include <stdio.h>
int main() {
 int i, idade, soma = 0;
 for (i = 1; i <= 3; i++) {
 printf("Idade do individuo %d: ", i);
 scanf("%d", &idade);
 soma += idade;
 }
 printf("Media de idade = %.2f\n", soma / 3.0);
 return 0;
}


Questão 17: Ler os lados de um triângulo retângulo e calcular a hipotenusa.
#include <stdio.h>
#include <math.h>
int main() {
 float a, b;
 printf("Cateto a: ");
 scanf("%f", &a);
 printf("Cateto b: ");
 scanf("%f", &b);
 printf("Hipotenusa = %.4f\n", sqrt(a*a + b*b));
 return 0;
}


Questão 18: Imprimir a tabuada do número 4.
#include <stdio.h>
int main() {
 int i;
 for (i = 1; i <= 10; i++) {
 printf("4 x %d = %d\n", i, 4 * i);
 }
 return 0;
}


Questão 19: Ler 5 números e imprimir quantos são positivos.
#include <stdio.h>
int main() {
 int i, n, pos = 0;
 for (i = 0; i < 5; i++) {
 printf("Digite o numero %d: ", i + 1);
 scanf("%d", &n);
 if (n > 0) pos++;
 }
 printf("Numeros positivos digitados: %d\n", pos);
 return 0;
}


Questão 20: Ler 10 números e indicar a quantidade de pares e ímpares.
#include <stdio.h>
int main() {
 int i, n, pares = 0, impares = 0;
 for (i = 0; i < 10; i++) {
 printf("Digite o numero %d: ", i + 1);
 scanf("%d", &n);
 if (n % 2 == 0) pares++;
 else impares++;
 }
 printf("Pares: %d | Impares: %d\n", pares, impares);
 return 0;
}


Questão 21: Ler dois inteiros e mostrar o produto via somas sucessivas.
#include <stdio.h>
int main() {
 int a, b, i, produto = 0;
 printf("Digite dois inteiros: ");
 scanf("%d %d", &a, &b);
 for (i = 0; i < b; i++) {
 produto += a;
 }
 printf("%d x %d = %d (por somas sucessivas)\n", a, b, produto);
 return 0;
}


Questão 22: Tabuada de números solicitados com pergunta de continuidade.
#include <stdio.h>
int main() {
 int num, i, continua = 1;
 while (continua == 1) {
 printf("Digite um numero para a tabuada: ");
 scanf("%d", &num);
 for (i = 1; i <= 10; i++) {
 printf("%d * %d = %d\n", num, i, num * i);
 }
 printf("Deseja continuar? (1-SIM / 0-NAO): ");
 scanf("%d", &continua);
 }
 return 0;
}


Questão 23: Pesquisa de altura e sexo: maior/menor altura, nº de homens, média mulheres, %
mulheres < 1,68.
#include <stdio.h>
int main() {
 float altura, maior = -1, menor = 999, somaM = 0;
 int sexo, homens = 0, mulheres = 0, mulhAbaixo = 0;
 printf("Digite altura e sexo (1=masc, 2=fem). Altura <= 0 encerra.\n");
 while (1) {
 printf("Altura: ");
 scanf("%f", &altura);
 if (altura <= 0) break;
 printf("Sexo (1=masc, 2=fem): ");
 scanf("%d", &sexo);
 if (altura > maior) maior = altura;
 if (altura < menor) menor = altura;
 if (sexo == 1) homens++;
 else {
 mulheres++;
 somaM += altura;
 if (altura < 1.68) mulhAbaixo++;
 }
 }
 printf("Maior altura: %.2f | Menor: %.2f\n", maior, menor);
 printf("Numero de homens: %d\n", homens);
 if (mulheres > 0) {
 printf("Media altura mulheres: %.2f\n", somaM / mulheres);
 printf("%% mulheres abaixo 1,68: %.1f%%\n",
 (float)mulhAbaixo / mulheres * 100);
 }
 return 0;
}


Questão 24: Calcular o somatório S = 50/1 + 49/2 + 48/3 + ... + 1/50.
#include <stdio.h>
int main() {
 float s = 0;
 int i;
 for (i = 1; i <= 50; i++) {
 s += (float)(51 - i) / i;
 }
 printf("Somatorio S = %.4f\n", s);
 return 0;
}


Questão 25: Calcular a área total de uma residência com cômodos retangulares.
#include <stdio.h>
int main() {
 float L, C, total = 0;
 int continua = 1;
 while (continua == 1) {
 printf("Largura do comodo: ");
 scanf("%f", &L);
 printf("Comprimento do comodo: ");
 scanf("%f", &C);
 total += L * C;
 printf("Deseja continuar? (1-SIM / 0-NAO): ");
 scanf("%d", &continua);
 }
 printf("Area total da residencia: %.2f m2\n", total);
 return 0;
}


Questão 26: Imprimir sequência triangular de 1 a n.
#include <stdio.h>
void imprimeTriangulo(int n) {
 int i, j;
 for (i = 1; i <= n; i++) {
 for (j = 0; j < i; j++) {
 printf("%d ", i);
 }
 printf("\n");
 }
}
int main() {
 int n;
 printf("Digite n: ");
 scanf("%d", &n);
 imprimeTriangulo(n);
 return 0;
}


Questão 27: Raiz quadrada pelo método de soma de ímpares consecutivos.
#include <stdio.h>
int main() {
 int N, soma, impar, M;
 while (1) {
 printf("Digite N (0 encerra): ");
 scanf("%d", &N);
 if (N == 0) break;
 soma = 0; impar = 1; M = 0;
 while (soma < N) {
 soma += impar;
 impar += 2;
 M++;
 }
 if (soma == N)
 printf("Raiz quadrada de %d = %d (%d termos)\n", N, M, M);
 else
 printf("%d nao e um quadrado perfeito.\n", N);
 }
 return 0;
}


Questão 28: Pesquisa com 50 pessoas: média mulheres, média pop., % homens, qtd. mulheres, %
mulheres < 1,65.
#include <stdio.h>
int main() {
 float altura, somaF = 0, somaTotal = 0;
 int sexo, homens = 0, mulheres = 0, mulhAbaixo = 0, i;
 for (i = 0; i < 50; i++) {
 printf("Pessoa %d - Altura: ", i + 1);
 scanf("%f", &altura);
 printf("Sexo (0=masc, 1=fem): ");
 scanf("%d", &sexo);
 somaTotal += altura;
 if (sexo == 0) homens++;
 else {
 mulheres++;
 somaF += altura;
 if (altura < 1.65) mulhAbaixo++;
 }
 }
 printf("a) Media altura mulheres: %.2f\n", somaF / mulheres);
 printf("b) Media altura populacao: %.2f\n", somaTotal / 50.0);
 printf("c) Percentual de homens: %.1f%%\n", (float)homens / 50 * 100);
 printf("d) Quantidade de mulheres: %d\n", mulheres);
 printf("e) %% mulheres abaixo 1,65: %.1f%%\n",
 (float)mulhAbaixo / mulheres * 100);
 return 0;
}


Questão 29: Diárias de hotel com desconto e relatório de hóspedes.
#include <stdio.h>
int main() {
 int dias, hospedes = 0, longos = 0;
 float diaria = 150.0, desconto, valor, totalValores = 0, maior = 0;
 while (1) {
 printf("Dias de permanencia (0 encerra): ");
 scanf("%d", &dias);
 if (dias == 0) break;
 hospedes++;
 if (dias > 20) longos++;
 if (dias <= 5) desconto = 0.05;
 else if (dias <= 10) desconto = 0.10;
 else desconto = 0.15;
 valor = dias * diaria * (1 - desconto);
 printf("b) Valor do hospede %d: R$ %.2f\n", hospedes, valor);
 totalValores += valor;
 if (valor > maior) maior = valor;
 }
 printf("a) Hospedes > 20 dias: %d\n", longos);
 printf("c) Media contas pagas: R$ %.2f\n", totalValores / hospedes);
 printf("e) Maior conta paga: R$ %.2f\n", maior);
 return 0;
}


**SEÇÃO: EXERCÍCIOS DE FIXAÇÃO

Questão 30: Ler um número natural entre 0 e 9 e imprimir sua tabuada.
#include <stdio.h>
int main() {
 int n, i;
 do {
 printf("Digite um numero entre 0 e 9: ");
 scanf("%d", &n);
 } while (n < 0 || n > 9);
 for (i = 1; i <= 10; i++) {
 printf("%d x %d = %d\n", n, i, n * i);
 }
 return 0;
}


Questão 31: Calcular quanto um fumante gastou em cigarros ao longo dos anos.
#include <stdio.h>
int main() {
 int anos, cigarrosPorDia;
 float precoCarteira, total;
 printf("Anos fumando: ");
 scanf("%d", &anos);
 printf("Cigarros por dia: ");
 scanf("%d", &cigarrosPorDia);
 printf("Preco da carteira (20 cigarros): R$ ");
 scanf("%f", &precoCarteira);
 total = (cigarrosPorDia / 20.0) * precoCarteira * 365 * anos;
 printf("Total gasto: R$ %.2f\n", total);
 return 0;
}


Questão 32: Ler o raio de um círculo e calcular seu comprimento (circunferência).
#include <stdio.h>
#define PI 3.14159265
int main() {
 float r;
 printf("Raio do circulo: ");
 scanf("%f", &r);
 printf("Comprimento = %.4f\n", 2 * PI * r);
 return 0;
}


Questão 33: Ler o raio de um círculo e calcular sua área.
#include <stdio.h>
#define PI 3.14159265
int main() {
 float r;
 printf("Raio do circulo: ");
 scanf("%f", &r);
 printf("Area = %.4f\n", PI * r * r);
 return 0;
}


Questão 34: Ler o raio de uma esfera e calcular seu volume.
#include <stdio.h>
#define PI 3.14159265
int main() {
 float r;
 printf("Raio da esfera: ");
 scanf("%f", &r);
 printf("Volume = %.4f\n", (4.0/3.0) * PI * r * r * r);
 return 0;
}


Questão 35: Ler o raio e a altura de um cilindro e calcular seu volume.
#include <stdio.h>
#define PI 3.14159265
int main() {
 float r, h;
 printf("Raio do cilindro: ");
 scanf("%f", &r);
 printf("Altura do cilindro: ");
 scanf("%f", &h);
 printf("Volume = %.4f\n", PI * r * r * h);
 return 0;
}


Questão 36: Calcular o número de lâmpadas necessárias para iluminar um cômodo.
#include <stdio.h>
int main() {
 float largura, comprimento, potencia, area, wattsNec;
 int lampadas;
 printf("Potencia da lampada (watts): ");
 scanf("%f", &potencia);
 printf("Largura do comodo (m): ");
 scanf("%f", &largura);
 printf("Comprimento do comodo (m): ");
 scanf("%f", &comprimento);
 area = largura * comprimento;
 wattsNec = area * 18.0;
 lampadas = (int)(wattsNec / potencia);
 if ((wattsNec / potencia) > lampadas) lampadas++;
 printf("Numero de lampadas necessarias: %d\n", lampadas);
 return 0;
}


Questão 37: Motorista: quilometragem, km/L e custo da viagem.
#include <stdio.h>
int main() {
 float odBefore, odAfter, litros, preco, km, kmL, custo;
 printf("Odometro antes da viagem: ");
 scanf("%f", &odBefore);
 printf("Odometro apos a viagem: ");
 scanf("%f", &odAfter);
 printf("Litros de combustivel gastos: ");
 scanf("%f", &litros);
 printf("Preco do combustivel (R$/L): ");
 scanf("%f", &preco);
 km = odAfter - odBefore;
 kmL = km / litros;
 custo = litros * preco;
 printf("a) Quilometragem rodada: %.2f km\n", km);
 printf("b) Consumo: %.2f km/L\n", kmL);
 printf("c) Custo da viagem: R$ %.2f\n", custo);
 return 0;
}


Questão 38: Calcular salário líquido de um funcionário.
#include <stdio.h>
int main() {
 char nome[50];
 int horas, dependentes;
 float salBruto, desconto, salLiquido;
 printf("Nome do funcionario: ");
 scanf("%s", nome);
 printf("Horas trabalhadas: ");
 scanf("%d", &horas);
 printf("Numero de dependentes: ");
 scanf("%d", &dependentes);
 salBruto = horas * 3.0 + dependentes * 100.0;
 desconto = horas * 3.0 * 0.135;
 salLiquido = salBruto - desconto;
 printf("Funcionario: %s\n", nome);
 printf("Salario liquido: R$ %.2f\n", salLiquido);
 return 0;
}


Questão 39: Calcular o custo ao consumidor de um carro novo.
#include <stdio.h>
int main() {
 float custo, custoConsumidor;
 printf("Custo de fabrica do carro: R$ ");
 scanf("%f", &custo);

 custoConsumidor = custo + custo * 0.28 + custo * 0.45;
 printf("Custo ao consumidor: R$ %.2f\n", custoConsumidor);
 return 0;
}


Questão 40: Calcular D = (R + S) / 2, onde R = (A+B)^2 e S = (B+C)^2.
#include <stdio.h>
int main() {
 int A, B, C;
 double R, S, D;
 printf("Digite A, B e C (inteiros positivos): ");
 scanf("%d %d %d", &A, &B, &C);
 R = (A + B) * (A + B);
 S = (B + C) * (B + C);
 D = (R + S) / 2.0;
 printf("R = %.0f | S = %.0f | D = %.2f\n", R, S, D);
 return 0;
}


Questão 41: Calcular salário mensal de vendedor com comissão.
#include <stdio.h>
int main() {
 int codigo, carrosVendidos;
 char nome[50];
 float totalVendas, salFixo, comissaoCarro, salMensal;
 printf("Codigo do vendedor: ");
 scanf("%d", &codigo);
 printf("Nome do vendedor: ");
 scanf("%s", nome);
 printf("Carros vendidos: ");
 scanf("%d", &carrosVendidos);
 printf("Valor total das vendas: R$ ");
 scanf("%f", &totalVendas);
 printf("Salario fixo: R$ ");
 scanf("%f", &salFixo);
 printf("Comissao por carro: R$ ");
 scanf("%f", &comissaoCarro);
 salMensal = salFixo + carrosVendidos * comissaoCarro + 0.05 * totalVendas;
 printf("Vendedor [%d] %s - Salario mensal: R$ %.2f\n",
 codigo, nome, salMensal);
 return 0;
}


Questão 42: Converter temperatura de Celsius para Fahrenheit.
#include <stdio.h>
int main() {
 float C, F;
 printf("Temperatura em Celsius: ");
 scanf("%f", &C);
 F = C * 9.0 / 5.0 + 32;
 printf("%.2f C = %.2f F\n", C, F);
 return 0;
}


Questão 43: Converter temperatura de Fahrenheit para Celsius.
#include <stdio.h>
int main() {
 float C, F;
 printf("Temperatura em Fahrenheit: ");
 scanf("%f", &F);
 C = 5.0 / 9.0 * (F - 32);
 printf("%.2f F = %.2f C\n", F, C);
 return 0;
}


Questão 44: Imprimir escala de 0 a 50 graus C de 10 em 10, com equivalente F.
#include <stdio.h>
int main() {
 int C;
 float F;
 printf("%-10s %-10s\n", "Celsius", "Fahrenheit");
 for (C = 0; C <= 50; C += 10) {
 F = C * 9.0 / 5.0 + 32;
 printf("%-10d %.2f\n", C, F);
 }
 return 0;
}


Questão 45: Calcular a soma dos elementos de uma PA.
#include <stdio.h>
int main() {
 float r, a1, an, soma;
 int n;
 printf("Primeiro termo: ");
 scanf("%f", &a1);
 printf("Razao: ");
 scanf("%f", &r);
 printf("Ultimo termo: ");
 scanf("%f", &an);

 n = (int)((an - a1) / r) + 1;
 soma = (a1 + an) * n / 2.0;
 printf("Numero de termos: %d\n", n);
 printf("Soma da PA = %.2f\n", soma);
 return 0;
}


Questão 46: Calcular a distância euclidiana entre dois pontos.
#include <stdio.h>
#include <math.h>
int main() {
 float x1, y1, x2, y2, dist;
 printf("Ponto 1 (x1 y1): ");
 scanf("%f %f", &x1, &y1);
 printf("Ponto 2 (x2 y2): ");
 scanf("%f %f", &x2, &y2);
 dist = sqrt((x2-x1)*(x2-x1) + (y2-y1)*(y2-y1));
 printf("Distancia = %.4f\n", dist);
 return 0;
}


Questão 47: Empresa Sempre Venda: salário com comissão por produto e média salarial.
#include <stdio.h>
int main() {
 int i, qtd;
 float salFixo, comissao, salario, somaTotal = 0, maiorFixo = 0;
 int total = 1200;
 for (i = 1; i <= total; i++) {
 printf("Funcionario %d - Qtd produtos vendidos: ", i);
 scanf("%d", &qtd);
 printf("Salario fixo: R$ ");
 scanf("%f", &salFixo);
 if (qtd <= 5) comissao = 1.50;
 else if (qtd <= 50) comissao = 2.00;
 else comissao = 2.50;
 salario = salFixo + qtd * comissao;
 printf("a) Salario do mes: R$ %.2f\n", salario);
 somaTotal += salario;
 if (salFixo > maiorFixo) maiorFixo = salFixo;
 }
 printf("b) Media dos salarios: R$ %.2f\n", somaTotal / total);
 printf("c) Maior salario fixo: R$ %.2f\n", maiorFixo);
 return 0;
}


Questão 48: Bola quicando: distância percorrida e altura no n-ésimo salto.
#include <stdio.h>
int main() {
 float H, R, altura, distancia = 0;
 int N, i;
 printf("Altura inicial H: ");
 scanf("%f", &H);
 printf("Coeficiente de salto R (0 < R < 1): ");
 scanf("%f", &R);
 printf("Numero de saltos N: ");
 scanf("%d", &N);

 distancia = H;
 altura = H;
 for (i = 1; i <= N; i++) {
 altura *= R;
 distancia += altura;
 distancia += altura;
 if (i == N) distancia -= altura;
 }
 printf("Distancia percorrida apos %d saltos: %.4f\n", N, distancia);
 printf("Altura do %d-esimo salto: %.4f\n", N, altura);
 return 0;
}


Questão 49: Pesquisa de uso do restaurante universitário.
#include <stdio.h>
int main() {
 int vezes, total = 0, menos10 = 0, entre10e15 = 0, acima15 = 0;
 while (1) {
 printf("Vezes que usou o restaurante (negativo encerra): ");
 scanf("%d", &vezes);
 if (vezes < 0) break;
 total++;
 if (vezes < 10) menos10++;
 else if (vezes <= 15) entre10e15++;
 else acima15++;
 }
 if (total > 0) {
 printf("a) Menos de 10 vezes: %.1f%%\n", (float)menos10/total*100);
 printf("b) Entre 10 e 15 vezes: %.1f%%\n", (float)entre10e15/total*100);
 printf("c) Acima de 15 vezes: %.1f%%\n", (float)acima15/total*100);
 printf("d) Total de alunos: %d\n", total);
 }
 return 0;
}


Questão 50: Jogo de adivinhação: jogador-1 escolhe, jogador-2 tenta acertar em 4 chances.
#include <stdio.h>
int main() {
 int secreto, tentativa, i, acertou = 0;
 printf("Jogador 1, digite um numero entre 1 e 10: ");
 scanf("%d", &secreto);

 printf("\n--- Vez do Jogador 2 ---\n");
 for (i = 1; i <= 4; i++) {
 printf("Tentativa %d: ", i);
 scanf("%d", &tentativa);
 if (tentativa == secreto) {
 acertou = 1;
 printf("Parabens! Voce acertou na tentativa %d!\n", i);
 break;
 } else {
 printf("Errou! ");
 if (i < 4) printf("Tente novamente.\n");
 }
 }
 if (!acertou) {
 printf("\nVoce nao acertou. O numero era %d.\n", secreto);
 }
 return 0;
}


Questão 51: Desenhar um retângulo com '*', entre 1 e 20 linhas e colunas.
#include <stdio.h>
int main() {
 int linhas, colunas, i, j;
 printf("Numero de linhas (1-20): ");
 scanf("%d", &linhas);
 printf("Numero de colunas (1-20): ");
 scanf("%d", &colunas);

 if (linhas < 1) linhas = 1;
 if (linhas > 20) linhas = 20;
 if (colunas < 1) colunas = 1;
 if (colunas > 20) colunas = 20;
 for (i = 0; i < linhas; i++) {
 for (j = 0; j < colunas; j++) {
 printf("* ");
 }
 printf("\n");
 }
 return 0;
}


Questão 52: Pesquisa salarial: média de idade dos acidentados e total de salários líquidos.
#include <stdio.h>
int main() {
 float salBruto, salLiquido, totalSalLiq = 0, somaIdadeAc = 0;
 int idade, acidente, acidentados = 0;
 while (1) {
 printf("Salario bruto (negativo encerra): R$ ");
 scanf("%f", &salBruto);
 if (salBruto < 0) break;
 printf("Idade: ");
 scanf("%d", &idade);
 printf("Acidente de trabalho? (1-Sim / 0-Nao): ");
 scanf("%d", &acidente);
 if (salBruto > 1500.0)
 salLiquido = salBruto * (1 - 0.10);
 else
 salLiquido = salBruto;
 totalSalLiq += salLiquido;
 if (acidente == 1) {
 somaIdadeAc += idade;
 acidentados++;
 }
 }
 if (acidentados > 0)
 printf("a) Media de idade (acidentados): %.2f\n",
 somaIdadeAc / acidentados);
 else
 printf("a) Nenhum acidentado registrado.\n");
 printf("b) Total de salarios liquidos pagos: R$ %.2f\n", totalSalLiq);
 return 0;
}
