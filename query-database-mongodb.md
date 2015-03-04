compare mogodb and mysql : http://docs.mongodb.org/manual/reference/sql-comparison/
query php: http://www.php.net/manual/en/mongo.sqltomongo.php

		
Normal

		//Get iid of next element
                $cond['limit'] = 1;
		$order = array('ts'=>1);
		$cond['order'] = $order;
		$cond['where'] = array('iid' => array('$gt' => $row['iid']), 'type' => $row['type']);
		
		//$r is result of element has max ts
		$nt = $this->find($cond);
		
		//Find element before row
		///Get iid of prev element
		$order = array('ts'=>-1);
		$cond['order'] = $order;
		$cond['where'] = array('iid' => array('$lt' => $row['iid']), 'type' => $row['type']);
		
		//$r is result of element has max ts
		$pr = $this->find($cond)
Update

		$where = array('iid' => $row['iid']);
	            $view = $row['counter']['v']+$key;
	            $dataUpdate = array('$set' => array('counter.v' => $view));
	            $r1 = Dao_Node_Story::getInstance()->update($where ,$dataUpdate);
                Update All 
                $r = Dao_Node_Member::getInstance()->update($where1 ,$dataUpdate,  array('multiple' => true));
                  
Like

		  array('name' => array('$regex' => new MongoRegex("/.*$key.*/"), '$options'=>'i')),
In

		   foreach ($storyTypeInt as $i => $v)
			{
				$arr[$i]= (int) $i;
			}
		//su dung dung kieu, int,string,...
			where = array('status'=>'queued',
						   'type' => array('$in' => $arr)
				);
Like

		  array('name' => array('$regex' => new MongoRegex("/^$key/"))),
OR

		 $where = array('$or' => array(
					array("iid" => (int)$key), 
					array('name' => array('$regex' => new MongoRegex("/^$key/"))),
				));
## !=
    $where = array('status' => array('$ne'=>'de-active')

     
	[xem them](https://coderwall.com/p/aymsvw)	

$elemMatch

     { <field>: { $elemMatch: { <query1>, <query2>, ... } } }
    Eg: 
    "token": {
        "0": {
            "token": "54f6694df62ac4b709eefd3c",
            "ts": NumberInt(1425434957),
            "expire": "" 
           } 
      } 
     Query
    token : {$elemMatch : {token : "54f6694df62ac4b709eefd3c"}}

            