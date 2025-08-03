# COMANDOS DO ARC

# Pacman (Gerenciador de pacotes)

pacman -Syu                 "Atualizar o sistema"
pacman -S pacote            "Instala um pacote"
pacman -Rns pacote          "Remove o pacote com dependencias nao usadas"
pacman -Ss nome             "Busca por pacote"
pacman -Qi pacote           "Informacao sobre o pacote"



# YAY (AUR helper)

yay -S pacote               "Atualizar o sistema"
yay -Rns pacote             "Remove o pacote com dependencias nao usadas"
yay -Sua                    "Atualizar pacote AUR"


