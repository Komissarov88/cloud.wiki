2. Upload sequence

         Client                                        Server

    UPLOAD_REQUEST                      ->
    (client side file, file length)
                                        <-        UPLOAD_REQUEST
                                                  (job authkey, client side path)
    new CloudConnection()
               |
    UPLOAD                              ->
    (auth key, client side path)
                                                  pipeline change
                                                  (FileReadHandler)
                                                          |
                                        <-        UPLOAD_READY
                                                  (client side path)
    pipeline change
    (ChunkedWriteHandler)
               |
    close connection                    
                                                  
