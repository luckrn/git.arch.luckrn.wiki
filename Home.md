# Wiki git.arch.luckrn
Welcome

# ArchLinux
## Pacman

Mise à jour des paquets : **yaourt** et le script '**reflector**', le tout dans un alias (_~/.zshrc_) : 

`s='sudo /home/luke/bin/reflect_mirrors && echo -e "\n New one :";head -n 11 /etc/pacman.d/mirrorlist|tail -n 1; echo "\n";echo -e "\n";yaourt -Syu -a --noconfirm'`