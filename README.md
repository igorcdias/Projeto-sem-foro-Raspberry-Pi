# Projeto-sem-foro-Raspberry-Pi
código piscar o led
#include <pigpio.h>
#include <stdio.h>

int main(void) {
    // Inicializa a biblioteca pigpio
    if (gpioInitialise() < 0) {
        printf("Erro ao inicializar pigpio!\n");
        return 1;
    }

    // Define o pino 17 como saída
    gpioSetMode(17, PI_OUTPUT);

    // Exibe uma mensagem inicial
    printf("LED piscando na porta GPIO 17!\n");

    // Faz o LED piscar indefinidamente
    while (1) {
        // Acende o LED (coloca o pino em nível alto)
        gpioWrite(17, 1);
        // Aguarda 1 segundo
        gpioSleep(0, 1, 0);  // 1 segundo de delay

        // Desliga o LED (coloca o pino em nível baixo)
        gpioWrite(17, 0);
        // Aguarda 1 segundo
        gpioSleep(0, 1, 0);  // 1 segundo de delay
    }

    // Finaliza a biblioteca pigpio (não vai chegar aqui, pois o loop é infinito)
    gpioTerminate();

    return 0;
}




ACENDER O LED CONTINUAMENTE
#include <pigpio.h>
#include <stdio.h>

int main(void) {
    // Inicializa a biblioteca pigpio
    if (gpioInitialise() < 0) {
        printf("Erro ao inicializar pigpio!\n");
        return 1;
    }

    // Define o pino 17 como saída
    gpioSetMode(17, PI_OUTPUT);

    // Acende o LED (coloca o pino em nível alto)
    gpioWrite(17, 1);
    printf("LED aceso na porta GPIO 17!\n");

    // Deixa o LED aceso continuamente
    while (1) {
        // O LED permanecerá aceso, o loop não faz nada além de manter o programa rodando
    }

    // Finaliza a biblioteca pigpio (não vai chegar aqui, pois o loop é infinito)
    gpioTerminate();

    return 0;
}

PISCAR O LED 

#include <pigpio.h>
#include <stdio.h>

int main(void) {
    // Inicializa a biblioteca pigpio
    if (gpioInitialise() < 0) {
        printf("Erro ao inicializar pigpio!\n");
        return 1;
    }

    // Define o pino 17 como saída
    gpioSetMode(17, PI_OUTPUT);

    // Exibe uma mensagem inicial
    printf("LED piscando na porta GPIO 17!\n");

    // Faz o LED piscar indefinidamente
    while (1) {
        // Acende o LED (coloca o pino em nível alto)
        gpioWrite(17, 1);
        // Aguarda 1 segundo
        gpioSleep(0, 1, 0);  // 1 segundo de delay

        // Desliga o LED (coloca o pino em nível baixo)
        gpioWrite(17, 0);
        // Aguarda 1 segundo
        gpioSleep(0, 1, 0);  // 1 segundo de delay
    }

    // Finaliza a biblioteca pigpio (não vai chegar aqui, pois o loop é infinito)
    gpioTerminate();

    return 0;
}


SEMAFORO 
#include <stdio.h>
#include <pigpio.h>
#include <unistd.h> // Para sleep()

// Definição dos GPIOs
#define VERMELHO 17
#define AMARELO  27
#define VERDE    22

int main() {
    // Inicializar a biblioteca pigpio
    if (gpioInitialise() < 0) {
        fprintf(stderr, "Erro ao inicializar o pigpio.\n");
        return 1;
    }

    // Configurar os pinos como saída
    gpioSetMode(VERMELHO, PI_OUTPUT);
    gpioSetMode(AMARELO, PI_OUTPUT);
    gpioSetMode(VERDE, PI_OUTPUT);

    printf("Semáforo iniciado. Pressione Ctrl+C para sair.\n");

    while (1) {
        // Vermelho ON
        gpioWrite(VERMELHO, 1);
        gpioWrite(AMARELO, 0);
        gpioWrite(VERDE, 0);
        sleep(5);

        // Verde ON
        gpioWrite(VERMELHO, 0);
        gpioWrite(AMARELO, 0);
        gpioWrite(VERDE, 1);
        sleep(5);

        // Amarelo ON
        gpioWrite(VERMELHO, 0);
        gpioWrite(AMARELO, 1);
        gpioWrite(VERDE, 0);
        sleep(2);
    }

    // Finalizar a biblioteca (nunca será chamado neste loop infinito)
    gpioTerminate();
    return 0;
}

ALTERNANDO 

#include <stdio.h>
#include <stdlib.h>
#include <unistd.h>
#include <time.h>
#include <pigpio.h>

#define GPIO_VERMELHO 17
#define GPIO_AMARELO  27
#define GPIO_VERDE    22

void apagarTudo() {
    gpioWrite(GPIO_VERMELHO, 0);
    gpioWrite(GPIO_AMARELO,  0);
    gpioWrite(GPIO_VERDE,    0);
}

void inicializarGPIOs() {
    gpioSetMode(GPIO_VERMELHO, PI_OUTPUT);
    gpioSetMode(GPIO_AMARELO,  PI_OUTPUT);
    gpioSetMode(GPIO_VERDE,    PI_OUTPUT);
    apagarTudo();
}

void cicloSemaforo() {
    // Verde
    gpioWrite(GPIO_VERDE, 1);
    gpioWrite(GPIO_AMARELO, 0);
    gpioWrite(GPIO_VERMELHO, 0);
    sleep(5);

    // Amarelo
    gpioWrite(GPIO_VERDE, 0);
    gpioWrite(GPIO_AMARELO, 1);
    sleep(2);

    // Vermelho
    gpioWrite(GPIO_AMARELO, 0);
    gpioWrite(GPIO_VERMELHO, 1);
    sleep(5);
}

void pararParaPedestre() {
    printf("🚶 Pessoa apertou o botão! Parando semáforo...\n");

    // Verde off, amarelo on por 2s
    gpioWrite(GPIO_VERDE, 0);
    gpioWrite(GPIO_AMARELO, 1);
    gpioWrite(GPIO_VERMELHO, 0); // Garante que o vermelho ainda esteja apagado
    sleep(2);

    // Amarelo off, vermelho on
    gpioWrite(GPIO_AMARELO, 0);  // <<< Correção aqui
    gpioWrite(GPIO_VERMELHO, 1);
    sleep(5);
}

int main() {
    srand(time(NULL));

    if (gpioInitialise() < 0) {
        fprintf(stderr, "Erro ao iniciar pigpio!\n");
        return 1;
    }

    inicializarGPIOs();
    printf("Semáforo iniciado com pigpio (alternarand.c)\n");

    while (1) {
        int botao = rand() % 2;

        if (botao == 1) {
            pararParaPedestre();
        } else {
            cicloSemaforo();
        }
    }

    apagarTudo();
    gpioTerminate();
    return 0;
}
