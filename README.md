from turtle import Turtle

pen = Turtle()
pen.shape('circle')
screen = pen.getscreen() 
screen.listen()
pen.pensize(5)
pen_2 = Turtle()
pen_2.speed(10)
def drawing(x, y):
    pen.goto(x,y)

def move(x, y):
    pen.up()
    pen.goto(x,y)
    pen.down()

def up():
    pen.goto(pen.xcor(), pen.ycor() + 5)

def down():
    pen.goto(pen.xcor(), pen.ycor() - 5)

def left():
    pen.goto(pen.xcor() -5 , pen.ycor())

def right():
    pen.goto(pen.xcor() + 5, pen.ycor())

def red():
    pen.color('red')

def blue():
    pen.color('blue')

def grey():
    pen.color('gray') 

def green():
    pen.color('green')

def yellow():
    pen.color('yellow') 

def black():
    pen.color('black')

def violet():
    pen.color('violet')

def start():
    pen.begin_fill()

def end():
    pen.end_fill()

def draw_line(x, y, width):
    pen_2.up()
    pen_2.goto(x, y)
    pen_2.down()
    pen_2.width(width)
    pen_2.color('gray')
    pen_2.setheading(90)
    pen_2.forward(10)

def draw_symbol(x, y, symbol):
    pen_2.up()
    pen_2.goto(x, y)
    pen_2.down()
    pen_2.color('grey')
    pen_2.write(symbol, font = ('April', 12, 'normal'))
    
def rectangle(x, y, color):
    pen_2.color('black')
    pen_2.up()
    pen_2.goto(x, y)
    pen_2.down()
    pen_2.begin_fill()
    for i in range(4):
        pen_2.forward(40)
        pen_2.left(90)
    pen_2.color(color)
    pen_2.end_fill()

def size_5():
    pen.pensize(5)

def size_10():
    pen.pensize(10)

def size_15():
    pen.pensize(15)
    
def size_20():
    pen.pensize(20)

def size_25():
    pen.pensize(25)

def size_30():
    pen.pensize(30)

def size_5():
    pen.pensize(5)
rectangle(-230, 180, 'red')
draw_symbol(-220, 160, 'r')
rectangle(-170, 180, 'blue')
draw_symbol(-160, 160, 'b')
rectangle(-110, 180, 'green')
draw_symbol(-100, 160, 'g')
rectangle(-50, 180, 'yellow')
draw_symbol(-40, 160, 'y')
rectangle(10, 180, 'black')
draw_symbol(20, 160, 'u')
rectangle(70, 180, 'grey')
draw_symbol(80, 160, 't')
rectangle(130, 180, 'violet')
draw_symbol(140, 160, 'v')


pen.ondrag(drawing)
screen.onscreenclick(move)

screen.onkey(size_5, '1')
screen.onkey(size_10, '2')
screen.onkey(size_15, '3')
screen.onkey(size_20, '4')
screen.onkey(size_25, '5')
screen.onkey(size_30, '6')
screen.onkey(start, 'z')
screen.onkey(end, 'e')
screen.onkey(red, 'r')
screen.onkey(blue, 'b')
screen.onkey(green, 'g')
screen.onkey(yellow, 'y')
screen.onkey(black, 'u')
screen.onkey(grey, 't')
screen.onkey(violet, 'v')
screen.onkey(up, 'w')
screen.onkey(down, 's')
screen.onkey(left, 'a')
screen.onkey(right, 'd')

draw_line(200, 140, 5)
draw_line(200, 110, 10)
draw_line(200, 80, 15)
draw_line(200, 40, 20)
draw_line(200, 0, 25)
draw_line(200, -50, 30)
draw_symbol(220, 140, 1)
draw_symbol(220, 110, 2)
draw_symbol(220, 80, 3)
draw_symbol(220, 40, 4)
draw_symbol(220, 0, 5)
draw_symbol(220, -50, 6)
