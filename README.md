import java.awt.event.*;
import javax.swing.*;

public class Ahmed {

    public static void main(String[] args) {
    	String Sound=JOptionPane.showInputDialog("logen :");

        JFrame f = new JFrame("My First Frame");
        f.setSize(400, 300);
        f.setLayout(null);
        f.setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);

        JLabel L = new JLabel("Value: 0");
        L.setBounds(100, 100, 150, 30);

        JButton b = new JButton("Open New Frame");
        b.setBounds(100, 20, 150, 30);

        JSlider s = new JSlider(0, 100, 0);
        s.setBounds(100, 120, 200, 50);
        s.addChangeListener(e -> {
            int value = s.getValue();
            L.setText("Value: " + value);
    });

        b.setFocusable(true);
        s.setFocusable(true);

        f.addKeyListener(new KeyAdapter() {
            public void keyPressed(KeyEvent e) {
                System.out.println("Keyboard: "+e.getKeyChar());
            }
    });

        f.addMouseListener(new MouseAdapter() {
            public void mouseClicked(MouseEvent e) {
                System.out.println("Mouse: "+e.getX()+","+e.getY());            }
    });

        b.addActionListener(e -> {
            JFrame newF = new JFrame("New Frame");
            newF.setSize(300, 200);
            newF.setVisible(true);
    });

        f.add(L);
        f.add(b);
        f.add(s);
        f.setVisible(true);
    }
}
