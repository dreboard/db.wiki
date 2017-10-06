```
    /**
     * Get all albums
     *
     * @return ResultInterface|ResultSet
     * @throws \Exception
     */
    public function getAllAlbums()
    {
        $adapter = new Adapter(array(
            'driver' => 'Mysqli',
            'database' => 'zend',
            'username' => 'root',
            'password' => ''
        ));
        $sql = "CALL GetAlbums()";
        $statement = $adapter->query($sql);
        if($result = $statement->execute()){
            $resultSet = new ResultSet;
            $result = $resultSet->initialize($result);
            return $result;
        } else {
            throw new \Exception('Unable To Get albums');
        }


    }```