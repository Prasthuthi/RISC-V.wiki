  lw $t3, 4($sp)
L:bge $t0,$t3,X
  muli $t4,$t0,4
  add $t4,$t4,$a0
  lw $t6,0($t4)
  addi $t0,$t0,1
  muli $t5,$t2,4
  add $t5,$t5,$a2
  sw $t6,0($t5)
  addi $t2,$t2,1

 
merge(A1,A2,B,n1,n2);

  addi $a0,$sp,0
  addi $a1,$sp,80
  addi $a2,$sp,176
  lw $t8,160($sp)
  sw $t8,-8($sp)
  lw $t8,164($sp)
  sw $t8,-4($sp)
  addi $sp,$sp, -12
  jal merge
......
merge: sw4ra,0($sp)


sort(A,A1,n1);

sort:sw $ra,168($sp)
  lw $t8,172($sp)
  sw $t8,-12($sp)
  addi %t8,$sp,0
  sw $t8,-8($sp)
  lw $t8,160($sp)
  sw $t8,-4($sp)
  addi $sp,$sp,-184
  jal sort

  lw $ra,168($sp)
  addi $sp,$sp,184
  jr $ra
