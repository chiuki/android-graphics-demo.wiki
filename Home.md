# Getting coordinates from measurements

```python
# coordinates in pixels of the original vector graphics file
CORNER_A_X = 2218
CORNER_A_Y = 1956
SCALE_RL_TO_MAP = 0.05644

def RL_m_to_map_pix(dist_m):
    return dist_m/SCALE_RL_TO_MAP
```


```python
pix_dist_A=RL_m_to_map_pix(3.87)
```


```python
pix_dist_A
```




    68.56839121190646




```python
import math
def distance_cornerA(x,y):
    dist_1 = x-CORNER_A_X
    dist_2 = y-CORNER_A_Y
    return math.sqrt(dist_1*dist_1+dist_2*dist_2)
```

First we need to find coordinates of the reference points. 


```python
distance_cornerA(2149.5,1953)
```




    68.56566195990527




```python
# coordinates of point 1
POINT_1_X = 2149.5
POINT_1_Y = 1953
```


```python
# distance of point 2 in pixels
RL_m_to_map_pix(3.29)
```




    58.29199149539334




```python
distance_cornerA(2220,1898)
```




    58.034472514187634




```python
# coordinates of point 2
POINT_2_X = 2220
POINT_2_Y = 1898
```


```python
from sympy import *
```


```python
x = symbols('x')
y = symbols('y')
```


```python
def getLineFromPoints(*args,**kvargs):
    if (len(args)==4):
        y2=args[3]
        y1=args[1]
        x1=args[0]
        x2=args[2]
    elif (len(args)==2):
        y1=args[0][1]
        y2=args[1][1]
        x1=args[0][0]
        x2=args[1][0]
    print x1,x2,y1,y2
    a = y1-y2
    b = x2-x1
    c= x1*y2-x2*y1
    return a*x + b*y +c
```


```python
wall1B = getLineFromPoints(CORNER_A_X,CORNER_A_Y,POINT_2_X,POINT_2_Y)
```

    2218 2220 1956 1898



```python
wall1B
```




    58*x + 2*y - 132556




```python
# now let's find the equation of a line that is away from the wall by the specified amout
def getCcoef(dist,a,b,c):
    '''Takes distance and line abc coeffcients and returns c coefficient'''
    diff = dist * sqrt(a*a+b*b)
    return (N(c+diff), N(c-diff))
```


```python
# getting the C coeficient for beacon (1,1)
getCcoef(14,58,2,-132556)
```




    (-131743.517384801, -133368.482615199)




```python
RL_m_to_map_pix(0.79)
```




    13.997165131112688




```python
beacon_1_dist = 58*x+2*y-131743.5 # took the larger one
```


```python
from sympy.solvers import solve
```


```python
solve(58*x+2*1950-131743.5,x)[0].evalf() # solve returns list
```




    2204.19827586207




```python
R1_pix = RL_m_to_map_pix(1.08)
```


```python
beacon_1_R = (x-CORNER_A_X)*(x-CORNER_A_X) + (y-CORNER_A_Y)*(y-CORNER_A_Y)-R1_pix*R1_pix
```


```python
#finding intersections of the line and circle
eqs=(beacon_1_dist,beacon_1_R)
solve(eqs,x,y)
```




    [(2203.55848030551, 1968.55407114008), (2204.45755294864, 1942.48096448937)]




```python
BEACON_1_X=2203.6
BEACON_1_Y=1942.5
```

# Beacon 2


```python
RL_m_to_map_pix(0.37) # distance from the wall
```




    6.555634301913536




```python
getCcoef(6.56,58,2,-132556) # take the smaller one
```




    (-132175.293860307, -132936.706139693)




```python
solve(58*x+2*1950-132175.3,x)[0].evalf()
```




    2211.64310344828




```python
beacon_2_dist = 58*x+2*y-132175.3
```


```python
R2_pix = RL_m_to_map_pix(3.22) # distance to the corner
```


```python
beacon_2_R = (x-CORNER_A_X)*(x-CORNER_A_X) + (y-CORNER_A_Y)*(y-CORNER_A_Y)-R2_pix*R2_pix
```


```python
eqs2=(beacon_2_dist,beacon_2_R)
solve(eqs2,x,y)
```




    [(2209.50249477351, 2012.07765156808), (2213.39026057090, 1899.33244344380)]




```python
BEACON_2_X=2213.4
BEACON_2_Y=1899.3
```

# Beacon 3
*  first find the equation of the reference wall


```python
# coordinates of the 2 points on the wall
WALL_1_1 = [2222,1870]
WALL_1_2 = [2363,1876]
```


```python
# equation of the wall
wall2 = getLineFromPoints(WALL_1_1,WALL_1_2)
```

    2222 2363 1870 1876



```python
wall2
```




    -6*x + 141*y - 250338




```python
RL_m_to_map_pix(1.45)
```




    25.69099929128278




```python
getCcoef(25.7,-6,141,-250338)
```




    (-246711.020632813, -253964.979367187)




```python
# Find correct solution
solve(-6*2230+141*y-246711,y)[0].evalf()
```




    1844.61702127660




```python
# equation of the line through the beacon
b3_dist = -6*x + 141*y -246711
```


```python
# reference point above the outside doors
REF_1_X=2390
REF_1_Y=1895
```


```python
R3_pix=RL_m_to_map_pix(9.55+0.4)                                                                                                                 
```


```python
def makeCircle(px,py,R):
    return (x-px)*(x-px)+(y-py)*(y-py)-R*R
```


```python
beacon_3_R = makeCircle(REF_1_X,REF_1_Y,R3_pix)
```


```python
eqs3=(b3_dist,beacon_3_R)
```


```python
solve(eqs3,x,y)
```




    [(2221.17190324979, 1844.24135758510), (2562.52985906381, 1858.76722804527)]




```python
BEACON_3_X=2221.2
BEACON_3_Y=1844.2
```

# Beacon 4

* get the equation of the other wall using 2 points already defined


```python
wall3 = getLineFromPoints(CORNER_A_X,CORNER_A_Y,POINT_1_X,POINT_1_Y)
```

    2218 2151.5 1956 1953



```python
wall3
```




    3*x - 66.5*y + 123420.0




```python
dist_4_x=RL_m_to_map_pix(4.36)
```


```python
dist_4_y=RL_m_to_map_pix(0.64)
```


```python
wall1B
```




    58*x + 2*y - 132556




```python
getCcoef(dist_4_y,3,-66.5,123420)
```




    (124174.842066942, 122665.157933058)




```python
(122665+3*2151)/66.5
```




    1941.624060150376




```python
# take the larger one (is below)
b4_dist_y=3*x-66.5*y+122665.2
```


```python
wall1B
```




    58*x + 2*y - 132556




```python
getCcoef(dist_4_x,58,2,-132556)
```




    (-128072.826715771, -137039.173284229)




```python
(128072-2*1956)/58
```




    2140




```python
# take the larger one (is to the left)
b4_dist_x=58*x+2*y-128072.8
```


```python
eqs4=(b4_dist_x,b4_dist_y)
```


```python
solve(eqs4,x,y)
```




    {x: 2141.21428941237, y: 1941.18560704116}




```python
BEACON_4_X=2141.2
BEACON_4_Y=1941.2
```

# Beacon 5
* here starts the sequence of beacons with 2 reference points


```python
R_5_1=RL_m_to_map_pix(2.9)
```


```python
R_5_2=RL_m_to_map_pix(4.21)
```


```python
circ_5_1=makeCircle(POINT_1_X,POINT_1_Y,R_5_1)
```


```python
circ_5_2=makeCircle(POINT_2_X,POINT_2_Y,R_5_2)
```


```python
eqs5=(circ_5_1,circ_5_2)
solve(eqs5,x,y)
```




    [(2145.51312635685, 1901.96797944114), (2200.03343611124, 1969.87054704433)]




```python
BEACON_5_X=2145.5
BEACON_5_Y=1902
```

# Beacon 6
* let's make a function to make our live easier


```python
def getBeaconCoord(dist1,dist2,refPoint1=None,refPoint2=None):
    '''get pix coordinates given metric distances from points 1 and 2
    
        Uses different ref points if specified
    '''
    r1=RL_m_to_map_pix(dist1)
    r2=RL_m_to_map_pix(dist2)
    
    if(refPoint1 is None):
        px1=POINT_1_X
        py1=POINT_1_Y
    else:
        px1=refPoint1[0]
        py1=refPoint1[1]
    
    if(refPoint2 is None):
        px2=POINT_2_X
        py2=POINT_2_Y
    else:
        px2=refPoint2[0]
        py2=refPoint2[1]
        
    circ1=makeCircle(px1,py1,r1)
    circ2=makeCircle(px2,py2,r2)
    eqss=(circ1,circ2)
    res = solve(eqss,x,y)
    return res
```


```python
getBeaconCoord(3.67,3.38)
```




    [(2160.84770380943, 1888.65059664501), (2216.34922912386, 1957.77522362753)]




```python
BEACON_6_X=2160.8
BEACON_6_Y=1888.7
```


```python
BEACONS_X = []
```


```python
BEACONS_X.append(BEACON_1_X)
BEACONS_X.append(BEACON_2_X)
BEACONS_X.append(BEACON_3_X)
BEACONS_X.append(BEACON_4_X)
BEACONS_X.append(BEACON_5_X)
BEACONS_X.append(BEACON_6_X)
```


```python
BEACONS_Y= []
```


```python
BEACONS_Y.append(BEACON_1_Y)
BEACONS_Y.append(BEACON_2_Y)
BEACONS_Y.append(BEACON_3_Y)
BEACONS_Y.append(BEACON_4_Y)
BEACONS_Y.append(BEACON_5_Y)
BEACONS_Y.append(BEACON_6_Y)
```

# Beacon 7


```python
point3=(REF_1_X,REF_1_Y)
```


```python
point3
```




    (2390, 1895)




```python
getBeaconCoord(6.38,(13.29+0.4),refPoint2=point3)
```




    [(2153.76355029207, 1839.98226835034), (2205.41024029277, 2052.35701947389)]




```python
BEACONS_X.append(2153.8)
BEACONS_Y.append(1840)
```

# Beacon 8


```python
getBeaconCoord(4.18,8.37)
```




    [(2078.29938257954, 1941.74416253997), (2146.67561383486, 2026.90365055796)]




```python
BEACONS_X.append(2078.3)
BEACONS_Y.append(1941.7)
```

# Beacon 9


```python
getBeaconCoord(4.97,7.74)
```




    [(2082.86331749573, 1897.83445460177), (2190.53435494126, 2031.93383760211)]




```python
BEACONS_X.append(2082.9)
BEACONS_Y.append(1897.8)
```

# Beacon 10


```python
getBeaconCoord(8.46,9.52)
```




    [(2065.55454440200, 1830.19325063999), (2252.83872760140, 2063.44718789743)]




```python
BEACONS_X.append(2065.6)
BEACONS_Y.append(1830.2)
```

# Beacon 11


```python
cornerB=(1934,1954)
cornerA=(CORNER_A_X,CORNER_A_Y)
point2=(POINT_2_X,POINT_2_Y)
```


```python
getBeaconCoord(3.35,13.12,refPoint1=cornerB,refPoint2=point2)
```




    [(1990.79335213121, 1936.75067620954), (1993.10487705808, 1948.55596422892)]




```python
getBeaconCoord(12.8,3.34,refPoint1=cornerA,refPoint2=cornerB)
```




    [(1991.52279707047, 1967.89785048178), (1991.71282652461, 1940.91366799425)]




```python
math.sqrt((point2[0]-cornerB[0])**2+(point2[1]-cornerB[1])**2)
```




    295.16944286290885




```python
RL_m_to_map_pix(1)
```




    17.71793054571226




```python
RL_m_to_map_pix(3.35+13.15)
```




    292.3458540042523




```python
BEACONS_X.append(1991.7)
BEACONS_Y.append(1940.9)
```

# Beacon 12


```python
getBeaconCoord(9.28,12.87)
```




    [(1992.37594122910, 1911.59640051320), (2157.54833783372, 2117.31111264804)]




```python
BEACONS_X.append(1992.4)
BEACONS_Y.append(1911.6)
```

# Beacon 13


```python
getBeaconCoord(9.71,12.91)
```




    [(1991.40072605571, 1890.02092015445), (2178.40360583791, 2122.92450679228)]




```python
BEACONS_X.append(1991.4)
BEACONS_Y.append(1890)
```

# Beacon 14


```python
getBeaconCoord(13.90,8.19,refPoint1=cornerA,refPoint2=cornerB)
```




    [(2005.40511404923, 2080.32568461725), (2007.17717872581, 1828.69250054314)]




```python
BEACONS_X.append(2007.2)
BEACONS_Y.append(1828.7)
```

# Now converting to RL meters
* right handed coordinate system
    * z is pointing downwards
    * x is pointing along the wall with windows towards toillets
    * y is pointing from the building towards amsterdam


```python
def convertXpix(xpix):
    return(CORNER_A_X-xpix)*SCALE_RL_TO_MAP
```


```python
convertXpix(1991)
```




    12.811879999999999




```python
def convertYpix(ypix):
    return (ypix-CORNER_A_Y)*SCALE_RL_TO_MAP
```


```python
convertYpix(1889)
```




    -3.7814799999999997




```python
def convertBeaconCoords(xcoors,ycoors):
    if(len(xcoors)!=len(ycoors)):
        print "WTF: Fix your input! Arrays of different length"
        return -1
    rl_x=[]
    rl_y=[]
    for iBeacon in range(0,len(xcoors)):
        rl_x.append(convertXpix(xcoors[iBeacon]))
        rl_y.append(convertYpix(ycoors[iBeacon]))
    return rl_x,rl_y
```


```python
RL_xy = convertBeaconCoords(BEACONS_X,BEACONS_Y)
```


```python
f1=open('./testfile', 'w+')
for i in range (0,len(RL_xy[0])):
    f1.write("INSERT INTO \"beacons\" VALUES ('b16da7a0-0566-4828-aff5-1b04090e047b', 1, "+str(i+1)+", "+str(RL_xy[0][i])+", "+str(RL_xy[1][i])+", 0);\n")
```


```python

```