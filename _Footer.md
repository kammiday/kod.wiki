калькулятор
package otoplenie;


public abstract class Calc {
	
	
	public double mul(double Si , double Sob, double Soi, double Viodn,double Nodn) {
		Viodn=Nodn*Soi*(Si/Sob);
		
		return Viodn;
	}

}

ВЫХОД 1
package otoplenie;

import java.awt.event.ActionEvent;
import java.awt.event.ActionListener;

public class ListenerButton implements ActionListener {

	@Override
	public void actionPerformed(ActionEvent e) {
		String exitHat="Выйти?";
		String exitLow="Завершение работы программы";
		new Exit(exitHat, exitLow);

	}

}

ВЫХОД 2
package otoplenie;

import javax.swing.JOptionPane;

public class Exit {
	
	public Exit(String exitHat, String exitLow) {
		int exit = JOptionPane.showConfirmDialog(null,
	            exitHat,
	            exitLow,
	            JOptionPane.YES_NO_OPTION,
	            JOptionPane.WARNING_MESSAGE);
		
		if (JOptionPane.YES_OPTION==exit) {
			System.exit(1);
		}
		
	}

}

мэйн 
package electro;

public class Main {
	
	protected static  Gui_main gui;
	public static void main(String[] args) {
		String name = "Калькулятор для расчета стоимости отопления";
		String label = "Введите данные необходимые для расчета";
		gui = new Gui_main(name,label);
		
	}

}

интерфейс
кнопка 1
	JButton button_create = new JButton("Рассчитать");
	button_create.setBounds(20,400,150,40);
	ActionListener actionCreate = new ListenerCalc();
	button_create.addActionListener(actionCreate);
	main_panel.add(button_create);
