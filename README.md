# lav
public interface Dibujable {
    void dibujar();
}

public abstract class Figura implements Dibujable {
    public abstract double calcularArea();
    
    @Override
    public abstract void dibujar();
}
public class Circulo extends Figura implements Rotable {
    private double radio;
    
    public Circulo(double radio) {
        this.radio = radio;
    }
    
    @Override
    public double calcularArea() {
        return Math.PI * radio * radio;
    }
    
    @Override
    public void dibujar() {
        System.out.println("Dibujando un círculo con radio: " + radio);
    }
    
    @Override
    public void rotar() {
        System.out.println("Rotando el círculo");
    }
    
    public double getRadio() {
        return radio;
    }
    
    public void setRadio(double radio) {
        this.radio = radio;
    }
}
public class Cuadrado extends Figura {
    private double lado;
    
    public Cuadrado(double lado) {
        this.lado = lado;
    }
    
    @Override
    public double calcularArea() {
        return lado * lado;
    }
    
    @Override
    public void dibujar() {
        System.out.println("Dibujando un cuadrado con lado: " + lado);
    }
    
    public double getLado() {
        return lado;
    }
    
    public void setLado(double lado) {
        this.lado = lado;
    }
}


public class Main {
    public static void main(String[] args) {
        // Crear figuras
        Figura circulo = new Circulo(5.0);
        Figura cuadrado = new Cuadrado(4.0);
        
        // Polimorfismo con Figura
        System.out.println("=== Usando polimorfismo con Figura ===");
        Figura[] figuras = {circulo, cuadrado};
        
        for (Figura figura : figuras) {
            figura.dibujar();
            System.out.println("Área: " + figura.calcularArea());
            System.out.println("---");
        }
        
        // Usando interfaces específicas
        System.out.println("=== Usando interfaces específicas ===");
        
        if (circulo instanceof Rotable) {
            ((Rotable) circulo).rotar();
        }
        
        // Demostración de métodos específicos
        System.out.println("=== Métodos específicos ===");
        Circulo c = new Circulo(3.0);
        c.dibujar();
        c.rotar();
        System.out.println("Área del círculo: " + c.calcularArea());
        
        Cuadrado sq = new Cuadrado(5.0);
        sq.dibujar();
        System.out.println("Área del cuadrado: " + sq.calcularArea());
    }
}
