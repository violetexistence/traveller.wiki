# VOYAGE LENGTH
ALWAYS USE THE NAV COMPUTER to compute the jump line.

An estimate of travel time ($V$) can be computed manually using this procedure. These will produce safe approximations based on categories each factor (i.e. spectral class, diameter, acceleration, orbital position, etc.)

DO NOT EXCEED the specified limits when using this procedure.

ALWAYS USE THE NAV COMPUTER to compute the jump line.

$V=f(a_1)+T+f(a_2)$
 
 $T$
 > 168 hours (+/- 10%)
 > This is the j-drive constant of "one week" in jump space.
 
 $a$
> time to jump point (max)
> Repeat this for both origin ($a_1$) and destination ($a_2$).

$f$  
> time factor
> Applied to time (max) to get time adjusted for project positions of astral bodies.
> Repeat this for both origin and destination.
## compute_jump_type
Compute $a$ using Jump-Point Masking Table. 

![jump point masking table](https://github.com/violetexistence/traveller/blob/main/images/jump_point_masking_table.png)
### :free_jump
Compute $f$ based on Free Jump Point Table, below.

![free_jump_point_table](https://github.com/violetexistence/traveller/blob/main/images/free_jump_point_table.png)
### :masked_jump
Compute $\Theta$ based on the position of the jump point relative to the system primary.
## compute_theta
	roll 1d
	1-3: near side
	4-6: far side

### :near_side
$\Theta=0$. Travel time depends on the spectral class of the system primary. Compute $f$ using Travel Time Factor Table I.

![travel time factor table 2](https://github.com/violetexistence/traveller/blob/main/images/travel_time_factor_table_2.png)
### :far_side
Roll 1d to compute $\Theta$. Travel time depends on the position of the main world relative to the system primary. Compare the factor computed  using both Travel Time Factor Table I & II. $f$ is the higher of the two.

![travel time factor table 1](https://github.com/violetexistence/traveller/blob/main/images/travel_time_factor_table_1.png)