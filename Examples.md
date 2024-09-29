# Example1

[View 2D Divergence Example](https://github.com/jehiguera/Maxwell_Equations/blob/main/figures/example_divergence_2D.png)
```python
# 1. Define an instance of Gauss object with an initial Electric field E0. By default E0 = 1V/m
particle1 = Gauss()
particle2 = Gauss(E0=10)

# 2. Define the position of the particles
x1, y1 = particle1.gridLimits(-0.5, 0.5, 10)
x2, y2 = particle2.gridLimits(-0.1, 0.1, 20)

# 3. Creation of the meshgrid in 2 dimensions
X1, Y1 = particle1.mymeshgrid(x1, y1)
X2, Y2 = particle2.mymeshgrid(x2, y2)

# 4. Define the Components of the electric field in x and y directions.
Ex1, Ey1 = particle1.electricFieldVector(X1, Y1, verbose=True)
Ex2, Ey2 = particle2.electricFieldVector(X2, Y2, verbose=True)

# 5. Compute the partial derivative of electric field. Units V/m^2
dEx_dx1, dEy_dy1 = particle1.gradientElectricField(Ex1, x1, Ey1, y1, verbose=True)
dEx_dx2, dEy_dy2 = particle2.gradientElectricField(Ex2, x2, Ey2, y2, verbose=True)

# 6. Compute the Divergence of electric field, max value, abs max value. Units: Volts/meter^2 (V/m^2)
div_E1, abs_div_E1, max_abs_max_div_E1 = particle1.divergence_E(dEx_dx1, dEy_dy1, verbose=True)
div_E2, abs_div_E2, max_abs_max_div_E2 = particle2.divergence_E(dEx_dx2, dEy_dy2, verbose=True)

# 7. Generates a 2D quiver plot of the electric field and its divergence
particle1.figure_Div_E(X1, Y1, Ex1, Ey1, div_E1, max_abs_max_div_E1)
# particle2.figure_Div_E(X2, Y2, Ex2, Ey2, div_E2, max_abs_max_div_E2)

Example2
[View 3D Divergence Example](https://github.com/jehiguera/Maxwell_Equations/blob/main/figures/Example_divergencia2_3D.png)

#8 Generates a 3D representation of electric field and divergence
particle1.figure_Div_E_3D(X1, Y1, div_E1, max_abs_max_div_E1)

particle1.figure_Div_E_3D_vectors(X1,Y1,Ex1,Ey1,div_E1,max_abs_max_div_E1)