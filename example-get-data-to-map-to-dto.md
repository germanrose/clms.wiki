Query query = getSession().createSQLQuery("select e.empno, e.ename, d.dname  from EMP e, DEPT d where e.deptno = d.deptno and e.empno = :empno")
							.addScalar("empno", StandardBasicTypes.SHORT)
							.addScalar("ename", StandardBasicTypes.STRING)
							.addScalar("dname", StandardBasicTypes.STRING)
							.setResultTransformer(Transformers.aliasToBean(EmployeeSummary.class));
							
		query.setShort("empno", empno);
		
		System.out.println(query);
    	
		List list = query.list();
		if(list.isEmpty()) {
			System.out.println("list null");
			return null;
		} else {
			System.out.println("list not null");
			return (EmployeeSummary) list.get(0);
		}
		
	}