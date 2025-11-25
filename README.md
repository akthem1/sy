#include <stdio.h>
#include <pthread.h>
#include <unistd.h>

#define TAILLE 10

int tampon[TAILLE];
int index_global = 0;

pthread_mutex_t mutex;

void* producteur(void* a)
{
    int v = 1;
    while (1) {
        pthread_mutex_lock(&mutex);

        if (index_global < TAILLE) {
            tampon[index_global] = v;
            printf("[P] %d ajout %d\n", v, index_global);
            index_global++;
            v++;
        }

        pthread_mutex_unlock(&mutex);
        usleep(200000);
    }
}

void* consommateur(void* a)
{
    while (1) {
        pthread_mutex_lock(&mutex);

        if (index_global > 0) {
            index_global--;
            printf("   [C] %d supr %d\n", tampon[index_global], index_global);
        }

        pthread_mutex_unlock(&mutex);
        usleep(300000);
    }
}

int main()
{
    pthread_mutex_init(&mutex, NULL);

    pthread_t p, c;
    pthread_create(&p, NULL, producteur, NULL);
    pthread_create(&c, NULL, consommateur, NULL);

    pthread_join(p, NULL);
    pthread_join(c, NULL);

    pthread_mutex_destroy(&mutex);

    return 0;
}
