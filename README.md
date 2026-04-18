# Lista.Pratica
package Tabelas;

import javax.swing.JOptionPane;

public class Principal {

    public static void main(String[] args) {

        // TELA 1 - pedir nome
        String nome = JOptionPane.showInputDialog(null, "Informe qual é o seu nome");

        // TELA 2 - mostrar nome
        JOptionPane.showMessageDialog(null, "Seu nome é: " + nome);

        // TELA 3 - pergunta sobre programar
        int resposta1 = JOptionPane.showConfirmDialog(
                null,
                nome + ", você gosta de programar?",
                "Pergunta",
                JOptionPane.YES_NO_OPTION
        );

        if (resposta1 == JOptionPane.NO_OPTION) {
            JOptionPane.showMessageDialog(null, "Que pena! Programar é muito legal");
        } else {
            JOptionPane.showMessageDialog(null, "Que bom! Continue praticando");
        }

        // TELA 4 - pergunta sobre objeto
        int resposta2 = JOptionPane.showConfirmDialog(
                null,
                "Você acha que objeto é legal?",
                "Pergunta",
                JOptionPane.YES_NO_OPTION
        );

        if (resposta2 == JOptionPane.YES_OPTION) {
            JOptionPane.showMessageDialog(null, "Sim - Objeto é legal 🚀");
        } else {
            int outra = JOptionPane.showConfirmDialog(
                    null,
                    "Então você acha que é sofrimento?",
                    "Pergunta",
                    JOptionPane.YES_NO_OPTION
            );

            if (outra == JOptionPane.YES_OPTION) {
                JOptionPane.showMessageDialog(null, "Não - Objeto é sofrimento 😢");
            } else {
                JOptionPane.showMessageDialog(null, "Talvez - Quero aprender 💡");
            }
        }
    }
}
