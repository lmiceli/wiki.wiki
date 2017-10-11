```

public boolean isWifiEnabled() {

    ConnectivityManager connManager = (ConnectivityManager) getSystemService(Context.CONNECTIVITY_SERVICE);
    NetworkInfo activeNetworkInfo = connManager.getActiveNetworkInfo();

    if (activeNetworkInfo != null
        && activeNetworkInfo.getType() == ConnectivityManager.TYPE_WIFI
        && activeNetworkInfo.isConnected()) {
      return true;
    }

    return false;
  }

```