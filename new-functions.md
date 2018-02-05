--on player script
--new 
private IENumerator AttackShield() {
   if(!isAttacking){
      myAnimator.SetBool("attackShield", true);
      isAttackingShield = true;
      yield return new WaitForSeconds(3); //tempo de cast da magia

      StopAttackShield();
   }
}
--nos inputs (getKeyDown) pega quando clica apenas, validar isso pra vida e mana.
Input espaço pro ataque: attackShieldRoutine = StartCoroutine(AttackShield());

--on character script
declara protected Couroutine attackShieldRoutine;
declarar protected bool isAttacking = false;
trocar private to protected -> MyAnimator
na função que puxa o IsMoving adicionar
StopAttackShield(), adicionar else if
else if(isAttackingShield) {
   ActivateLayer("AttackShieldLayer");
}

criar função

public void StopAttackShield() {
   if (attackShieldRoutine != null) {
      StopCoroutine(attackShieldRoutine);
      isAttackingShield = false;
      myAnimator.SetBool("attackShield", false);
   }
   

}

--no layer de AttackShieldLayer, criar estado Wait, e definir como default.
Fazer transições ida e volta entre os estados de AttackShield e Wait
criar parametro bool chamado attackShield
definir condição de true e false para as transições acontecerem (ajeitar transições para deixar padrão com as outras)

--animações
ir em todas as animações de ataque e morte e definir loop como false.