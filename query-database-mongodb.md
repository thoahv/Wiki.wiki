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
Like

		   $where = array('name' => array('$regex' => new MongoRegex("/^$key/")));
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

		  $dao = Dao_Node_League::getInstance();
    		$where = array( 'id' => get_value('id'));
		$ret=$dao->findOne($where);
OR

		 $where = array('$or' => array(
					array("iid" => (int)$key), 
					array('name' => array('$regex' => new MongoRegex("/^$key/"))),
				));
## !=
    $where = array('status' => array('$ne'=>'de-active')

     
		

            