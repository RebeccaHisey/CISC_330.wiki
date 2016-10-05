CISC 330 assignment 1

1. Find the intersection between a line and a plane
 - Given 2 points on a line, start by finding the direction vector and normalizing it by dividing it by it's length
 - The computed intersection is given by the following formula:
     - ci = d*l + l0
     - where ci is the computed intersection
     - l is the unit direction vector of the line
     - l0 is a point on the line
     - d is a scalar
 - d = ((p0 - l) . n )/ (l . n)
     - p0 is a point on the plane
     - l is the unit direction vector of the line
     - n is the normal vector of the plane

2. Find the intersection of two lines
  - Given 2 points on two different lines, start by finding the direction vector of each line just as in question 1
  - Find a line that is perpendicular to both lines by computing the cross product
  - L1 = P1 + t1*v1
  - L2 = P2 + t2*v2
  - where: L1, P1 are points on the first line
  - L2, P2 are points on the second line
  - t1, t2 are scalars
  - v1, v2 are the unit direction vectors for each line
  - the lines intersect when L1 = L2
  - create the same equation for the vector we got from the cross product of line 1 and line 2
  - set P3 = L2 and L3 = L1 these will be the points that are closest to the intersection
  - perform these substitutions in the equation for the 3rd line
  - solve the system of linear equations to get the t values
  - compute the midpoint between the two lines M = (L1 + L2)/2 
  - the error metric I used was the distance from the midpoint to L1 
     - since M is halfway between L1 and L2 the distance from M to L2 should be the same

3. Find the intersection of N lines
  - Find the unit direction vector for each pair of points
  - perform a pairwise comparison to find the intersection point of each pair of lines using the function from question 2
  - compute the average of these points to find the symbolic intersection
  - the error metric is the standard deviation
  - To deal with outliers that could affect the symbolic intersection, check to see if each intersection point between
    each pair of lines is more than 2 standard deviations away from the symbolic intersection
  - if it is we can eliminate that point and recompute the intersection

4. Find the intersection of a line with an ellipsoid centred at the origin
  - find the unit direction vector of the line
  - the equation of the ellipsoid is (x^2 / a^2) + (y^2 / b^2) + (z^2 / c^2) = 1
      - need to solve for x, y and z
  - equation for the line is L = P + t*v
  - by expanding the equation we get:
  -    ((b*c*vx)^2 + (a*c*vy)^2 + (a*b*vz)^2)*(t^2) + ((2 * (b*c)^2 * Px*vx)+(2 * (a*c)^2 * Py*vy)+(2 * (a*b)^2 *Pz*vz))*t
             + ((b*c*Px)^2 + (b*c*Px)^2  + (b*c*Px)^2 - (a*b*c)^2)
  - we can plug this into the quadratic formula to solve for t
  - if the quadratic formula yields complex roots there is no intersection point
  - if the quadratic formula yields the same value twice there is 1 intersection point
  - if the quadratic formula yields two different values there are two intersection points
  - plug the value(s) for t into the equation of the line to solve for the intersection points

