# Semáforo Composto com Controle de Pedestres 🚦

Projeto de automação de um sistema de semáforo duplo (veículos e pedestres) utilizando Arduino Uno desenvolvido no Tinkercad.

## 🛠️ Componentes Utilizados
* 1x Arduino Uno R3
* 1x Protoboard
* 5x LEDs (2x Vermelhos, 1x Amarelo, 2x Verdes)
* 5x Resistores de 220Ω
* Jumpers de conexão

## 📐 Circuito
![Esquema do Circuito](./circuito.png)

## 🔄 Lógica de Funcionamento
1. **Fase 1**: Sinal verde para carros e vermelho para pedestres (5 segundos).
2. **Fase 2**: Sinal amarelo para carros e vermelho para pedestres (2 segundos).
3. **Fase 3**: Sinal vermelho para carros e verde para pedestres (5 segundos).
4. **Fase 4**: O sinal de pedestre vermelho pisca 3 vezes como alerta antes de reiniciar o ciclo.