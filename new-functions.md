--on player script
--new 
private IENumerator AttackShield() {
   myAnimator.SetBool("attackShield", true);
   isAttacking = true;
   yield return new WaitForSeconds(3); //tempo de cast da magia
}
--nos inputs (getKeyDown) pega quando clica apenas, validar isso pra vida e mana.
Input espaço pro ataque: StartCoroutine(AttackShield());

--on character script
declarar protecte bool isAttacking = false;
trocar private to protected -> MyAnimator
na função que puxa o IsMoving, adicionar else if
else if(isAttacking) {
   ActivateLayer("AttackShieldLayer");
}

--no layer de AttackShieldLayer, criar estado Wait, e definir como default.
Fazer transições ida e volta entre os estados de AttackShield e Wait
criar parametro bool chamado attackShield
definir condição de true e false para as transições acontecerem (ajeitar transições para deixar padrão com as outras)

