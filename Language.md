A purpose-built low-level assembly language is provided. This allows you to make your own custom generators without needing to edit the project. The design of the language favours instruction execution speed in Scratch. The data types are also similar to Scratch and Scratch is responsible for type casting.

# Syntax

Statements are separated by semicolons `;`. The language does not rely on newlines or indentation as it may be inputted through a Scratch ask-and-wait block. Comments also must be ended with semicolons.

There are 3 kinds of statements: instructions, comments, and labels. Instructions are for code that executes. Comments are for providing human-readable documentation to the code and have no impact on execution speed. Labels are locations that the instruction pointer may jump to through use of a jump instruction.

An instruction consists of a name followed by a number of arguments, separated by spaces. The following prints the string `Hello, world!` to the output list:

```
print "Hello, world!";
```

Comments start with the `#` symbol and may follow with any characters, until a semicolon indicating the end of the comment.

```
# This is a comment!;
```

Labels must start with the `@` symbol. This is followed by 1 or more alphanumeric characters. Don't forget to end the statement with a semicolon.

```
@loop_start;
```



# Examples

### Fibonacci

```
set a 0;
set b 1;
set i 0;
@loop_start;
	print a;
	add temp a b;
	set a b;
	set b temp;
	inc i;
	lteq should_repeat i 15;
	jump_if_true @loop_start should_repeat;
```


### Random noise

```
set canvas_size_x 12;
set canvas_size_y 12;
clear_canvas canvas_size_x canvas_size_y 1;
set iy 0;
@loop_start_y;
	set ix 0;
	@loop_start_x;
		random _h "0.0" "1.0";
		random _s "0.0" "0.5";
		random _v "0.5" "1.0";
		set_depositor_from_HSV _h _s _v;
		set_voxel ix iy 0;
		
		inc ix;
		lt res ix canvas_size_x;
		jump_if_true @loop_start_x res;

	inc iy;
	lt res iy canvas_size_y;
	jump_if_true @loop_start_y res;
```


### Sphere grid

```
set grid_size_x 12;
set grid_size_y 12;
set cell_size 8;
mul sphere_radius cell_size 0.4;

mul canvas_size_x grid_size_x cell_size;
mul canvas_size_y grid_size_y cell_size;
set canvas_size_z cell_size;

clear_canvas canvas_size_x canvas_size_y canvas_size_z;
set_depositor_from_sRGB 0.5 0.5 0.5;
draw_cuboid_corner_size 0 0 0 canvas_size_x canvas_size_y 1;

set iy 0;
@loop_start_y;
	add sphere_y iy 0.5;
	mul sphere_y sphere_y cell_size;
	div ty iy grid_size_y;
	
	set ix 0;
	@loop_start_x;
		add sphere_x ix 0.5;
		mul sphere_x sphere_x cell_size;
		div tx ix grid_size_x;
		
		set_depositor_from_sRGB tx 0.5 ty;
		draw_sphere sphere_x sphere_y sphere_radius sphere_radius;
		
		inc ix;
		lt res ix grid_size_x;
		jump_if_true @loop_start_x res;

	inc iy;
	lt res iy grid_size_y;
	jump_if_true @loop_start_y res;
```