Baseline subtraction can be made with using the baseline function:

    baseline(x::Array{Float64},y::Array{Float64},roi::Array{Float64},basetype::AbstractString,p::Array{Float64})

x and y are arrays with 1 column (can be vectors also) containing the x and y values.    
roi is an array contains the "region of interest", i.e. the places where you want to fit the baseline. For instance, if the baseline should fit the regions comprised between 750 and 800 cm-1, and 1250 and 1300 cm-1:  
  
    roi = [[750 800]; [1250 1300]]

basetype is the type of baseline that you want to use. For now, only polynomial baseline are available (indicated as "poly"). With changing the polynomial degree p from 0 to as high as you want, it actually offers a broad range of possibility. For instance, for subtracting a constant baseline,    

    p = [1.0]     
   
For a linear baseline,   
 
    p = [1.0, 1.0]   
   
For a second order polynomial baseline,    
  
    p = [1.0, 1.0, 1.0] 
   
with the last coefficient will be the one in front of x^2. This can continue as you want by adding more 1.0 values to p.

In the next future: cubic spline baseline will be implemented!