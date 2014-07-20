# Welcome to TheBoardLibrary FAQ!

## HOW DO I GET STARTED?

To get started with the Board Library, you should know how to (conceptually) make a piece and then add that piece to a board for game play.


**The first step to making a Piece is to open a sample image of an existing Piece, and reuse the same size of that Piece for your own custom image.**

**The size of the Piece image is `54px in width` and  `138px in height`. If your new Piece is the same size (54 X 138) it will be drawn in the correct position and at the correct height. Some of us have used Gimp to edit the original image, but if you have Photoshop it would edit it just as well.**


### MAKE A PIECE - IMAGE
There is a sample piece within the Knighted project linked [here](https://github.com/cdm2012/TheBoardLibrary/blob/master/Knighted/res/drawable/n_.png) and another [here](https://github.com/cdm2012/TheBoardLibrary/blob/master/Knighted/res/drawable/n__.png). 

Which looks like the following images: ![The White Knight](https://github.com/cdm2012/TheBoardLibrary/blob/master/Knighted/res/drawable/n_.png)  ![The Black Knight](https://github.com/cdm2012/TheBoardLibrary/blob/master/Knighted/res/drawable/n__.png)


**The second step is to add your images in your drawable folder and then reference the images in your Piece class’ firstColor() and secondColor() methods.**


### MAKE A PIECE - CLASS
The following is a sample Piece from the Knighted, ChessWars, and United Kingdoms apps:

```

public class Knight extends Piece {

	public Knight(Context context, AttributeSet attrs) {
		super(context, attrs);
	}

	@Override
	protected int firstColor() {
		return R.drawable.n__;
	}

	@Override
	protected int secondColor() {
		return R.drawable.n_;
	}
	
	@Override
	public void setUpMoves() {
		
		move_1 = validateMove(MOVE_UP_LEFT + MOVE_LEFT);// 6
		move_2 = validateMove(MOVE_UP_LEFT + MOVE_UP);// 15;
		move_3 = validateMove(MOVE_UP_RIGHT + MOVE_UP);// 17;
		move_4 = validateMove(MOVE_UP_RIGHT + MOVE_RIGHT);// 10;
		move_5 = validateMove(MOVE_DOWN_RIGHT + MOVE_RIGHT);// -6;
		move_6 = validateMove(MOVE_DOWN_RIGHT + MOVE_DOWN);// -15;
		move_7 = validateMove(MOVE_DOWN_LEFT + MOVE_DOWN);// -17;
		move_8 = validateMove(MOVE_DOWN_LEFT + MOVE_LEFT);// -10;
	}
	
	private int validateMove(int move) {
		
		int possibleMove = fromCurPos(move);
		Piece p = getPieceAt(possibleMove);
		
		boolean hasPiece = p != null;
		boolean isOpponent = hasPiece && p.isOpponent(color);
		
		if(isOpponent || !hasPiece) 
			return possibleMove;
		
		return INVALID_MOVE;
	}

	protected String pieceLetter() {
		return "N";
	}
}

```


**The next step to making a Piece is to add your Pieces to the board in XML.**


### MAKE A PIECE - IN XML (ON THE BOARD)
The following is a sample of the Piece being used in an Android XML file in the Knighted game:

```
<us.the.mac.knighted.KnightedBoard
    xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:board="http://schemas.android.com/apk/res/us.the.mac.knighted"
    xmlns:tools="http://schemas.android.com/tools"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    tools:context=".Knighted" >

    <us.the.mac.knighted.pieces.Knight board:square="d4" board:color="white" />
    <us.the.mac.knighted.pieces.Knight board:square="f5" board:color="black" />

</us.the.mac.knighted.KnightedBoard>
```
** After taking the previous steps you have made you piece show on the board, and only need to add more Pieces or create you move logic for each one of your pieces.**