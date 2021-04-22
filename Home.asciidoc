Welcome to the cloud wiki!
1. Download sequence
`          
         Client                                    Server

    DOWNLOAD_REQUEST                ->
    (server side path)
                                    <-        DOWNLOAD_REQUEST
                                              (job authkey, file name, file length)
    new CloudConnection()
               |
    DOWNLOAD                        ->
    (auth key, client side path)
                                    <-        DOWNLOAD_READY
                                              (client side path)
    pipeline change                                   |
    (FileReadHandler)                         pipeline change
                                              (ChunkedWriteHandler)
                                                      |
                                              close connection
`