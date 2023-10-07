/*
 * 
 */
package electro;


public abstract class Calc {
	
	
	public double mul(double Si , double Sob, double Soi, double Viodn,double Nodn) {
		Viodn=Nodn*Soi*(Si/Sob);
		
		return Viodn;
	}
	
	
	public void getMultiAll() {

	}


}
