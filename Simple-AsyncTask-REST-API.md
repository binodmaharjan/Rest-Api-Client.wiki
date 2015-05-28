# Make it easy to fetch data from server or post data to server

For a working implementation of this project see the app/ folder.

## GET request
       ServerConnectorDTO connectorDTO = new ServerConnectorDTO();
        connectorDTO.setUrlToConnect("http://www.binod-maharjan.com.np/laugh/index.php/appconfig/controller?id=1&format=json");
        AsyncRestClient getTask= new AsyncRestClient(AsyncRestClient.RequestMethod.GET, connectorDTO, new HttpTaskListener() {
            @Override
            public void onApiResponseSuccess(int taskId, String response) {
                // response from server
                AppLog.logString(response);
            }

            @Override
            public void onApiResponseFailure(int taskId, FailureReason reason) {
                AppLog.logString("failed reason" + reason.toString());
            }

            @Override
            public void onApiResponseStart(int taskId) {
                // put ProgressDialog here to indicate data is pulling from server
            }

            @Override
            public void onApiResponseCancel(int taskId) {
            }
        });
        getTask.execute();
 
## POST
     List<BasicNameValuePair> params=new ArrayList<>();
                params.add(new BasicNameValuePair("id","1"));
                params.add(new BasicNameValuePair("name","Ram"));
                params.add(new BasicNameValuePair("age", "10"));

                ServerConnectorDTO connectorDTO1 = new ServerConnectorDTO();
                connectorDTO.setUrlToConnect("http://www.binod-maharjan.com.np/laugh/index.php/appconfig/entry");
                connectorDTO.setDataListNameValuePair(params);

                AsyncRestClient postTask=new AsyncRestClient(AsyncRestClient.RequestMethod.POST,connectorDTO, new HttpTaskListener() {
                    @Override
                    public void onApiResponseSuccess(int taskId, String response) {

                    }

                    @Override
                    public void onApiResponseFailure(int taskId, FailureReason reason) {

            }

            @Override
            public void onApiResponseStart(int taskId) {

            }

            @Override
            public void onApiResponseCancel(int taskId) {

            }
        });

        postTask.execute();

## Cancellation of task
    
@override
void onStop(){
super.onStop();
if (getTask!= null && getTask.getStatus() == AsyncTask.Status.RUNNING) {    
getTask.cancel(true);
}
}




