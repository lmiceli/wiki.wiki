ESTO FUNCIONA:
https://stackoverflow.com/a/28235860/687938
// IDX
slide up = from bottom enter
slide dwon = from bottom exit

https://developer.android.com/guide/topics/graphics/prop-animation.html


probar esto:

 @Optional
  @OnClick(R.id.select_language_change_language)
  public void changeLanguage(){
    selectionExit.setVisibility(View.VISIBLE);
    languageRecyclerView.setVisibility(View.VISIBLE);
    languageRecyclerView.setAlpha(0);
    AnimatorSet animatorSet = new AnimatorSet();
    animatorSet.playTogether(ObjectAnimator.ofFloat(languageRecyclerView, "alpha", 1));
    animatorSet.setDuration(200).start();
  }

  @Optional
  @OnClick(R.id.select_language_exit)
  public void selectionExit(){
    selectionExit.setVisibility(View.GONE);
    AnimatorSet animatorSet = new AnimatorSet();
    animatorSet.playTogether(ObjectAnimator.ofFloat(languageRecyclerView, "alpha", 0));
    animatorSet.addListener(new Animator.AnimatorListener() {
      @Override
      public void onAnimationStart(Animator animation) {

      }

      @Override
      public void onAnimationEnd(Animator animation) {
        languageRecyclerView.setVisibility(View.GONE);
      }

      @Override
      public void onAnimationCancel(Animator animation) {

      }

      @Override
      public void onAnimationRepeat(Animator animation) {

      }
    });
    animatorSet.setDuration(200).start();
  }
