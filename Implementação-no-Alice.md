# Implementação no Alice

## Classes e Objetos
- **Personagem (superclasse)** → atributos: nome, idioma, emoção, temDispositivo  
- **Subclasses:** Criança, Idosa, Comerciante, Prefeita  
- **DispositivoTradutor** → traduzir()  
- **Cidade** → cairBugGlobal(), restaurarServicos()

## Conceitos de OO
- **Abstração:** método traduzir simplificado.  
- **Encapsulamento:** emoção e idioma acessados por métodos.  
- **Herança:** Personagem → Criança, Idosa, Comerciante, Prefeita.  
- **Polimorfismo:** reagirFalha() diferente em cada personagem.  
- **Persistência de Estado:** bug do tradutor mantém status alterado até o final.

## Eventos no Alice
- **When the world starts:** iniciarCena(1).  
- **Trigger de Bug:** statusTradutor = “FALHANDO”.  
- **Override de reagirFalha():**  
  - Criança → gesto/desenho  
  - Idosa → fala devagar  
  - Comerciante → usa cartazes  
  - Prefeita → apresenta regras

## Duração
Cenas rápidas de 20s a 35s → total de 3 a 5 minutos.
