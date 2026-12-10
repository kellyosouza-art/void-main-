# void-main-
codigo em dart snippet feito com professor Jefersson, mostra a idade e determina se e uma criança, adoslescente, adulto ou uma pessoa idosa

void main() {
  int idade = 12;

  switch (idade) {
    case <= 12:
      print("crianca");
    case >= 13 && <= 17:
      print("adoslescente");
    case >= 17 && 60:
      print("adulto");
    case >= 60:
      print("idoso");
    default:
      print("Dia invalido!");
  }
}
