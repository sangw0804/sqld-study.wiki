> [실습 사이트](https://www.w3schools.com/sql/trysql.asp?filename=trysql_op_in)를 활용하세요.

## DDL

1. `Customers` 테이블을 활용하여 `tmp_customers` 테이블을 생성한다.
```
CREATE TABLE tmp_customers AS
SELECT * FROM Customers;
```
2. `tmp_customers`의 `CustomerName` 칼럼명을 `Name`으로 변경한다.
```
ALTER TABLE tmp_customers
RENAME COLUMN CustomerName TO Name;
```
3. `tmp_customers`을 삭제한다.
```
DROP TABLE tmp_customers;
```

## 데이터 조회하기

1. 파리와 런던 고객의 고객 이름과 주소, 도시를 조회한다.
```
SELECT CustomerName, Address, City 
FROM Customers
WHERE City IN ("Paris", "London");
```
2. 상품 가격이 50 ~ 70 사이인 상품 중 카테고리 ID가 7이하인 상품을 이름 오름차순으로 정렬한다.
```
SELECT * 
FROM Products
WHERE 
    Price >= 50 AND Price <= 70
    AND ProductID >= 50
ORDER BY ProductName;
```
3. 직원 중 BA 학위를 받은 사람 중 나이가 어린 3명의 `FirstName`, `LastName`을 출력한다.
```
SELECT FirstName, LastName
From Employees
WHERE Notes LIKE "%BA%"
ORDER BY BirthDate DESC
LIMIT 3;
```
4. 공급업자 정보를 국가, 도시, 주소, 우편번호 순으로 정렬하고 해당 정보만 출력한다. 이 때 주소에 쉼표(,)와 온점(.)이 있는 경우는 제외한다.
```
SELECT Country, City, Address, PostalCode 
FROM SUPPLIERS
ORDER BY Country, City, Address, PostalCode;
```

## 복잡한 데이터 조회하기

1. 200개 이상 팔린 상품명과 그 수량을 수량 기준 내림차순으로 보여주세요.
```
SELECT ProductName, TotalQuantity
FROM (
  SELECT Products.ProductName as ProductName, SUM(Quantity) as TotalQuantity
  FROM Products
  JOIN OrderDetails ON Products.ProductID = OrderDetails.ProductID
  GROUP BY Products.ProductId
)
WHERE TotalQuantity >= 200
ORDER BY TotalQuantity DESC;
```
2. 많이 주문한 순으로 고객 리스트(ID, 고객명)를 구해주세요.
```
SELECT CustomerID, CustomerName
FROM (
    SELECT Customers.CustomerID as CustomerID, Customers.CustomerName as CustomerName
    FROM Customers
    JOIN Orders ON Customers.CustomerID = Orders.CustomerID
)
GROUP BY CustomerID
ORDER BY Count(CustomerID) DESC;
```
3. 많은 돈을 지출한 순으로 고객 리스트를 구해주세요.
```
SELECT CustomerID, SUM(ProductID * Quantity) as TotalCost
FROM (
  SELECT *
  FROM (
      SELECT *
      FROM Orders
      JOIN OrderDetails ON Orders.OrderID = OrderDetails.OrderID
  ) as OrdersDetails
  JOIN Products ON OrdersDetails.ProductID = Products.ProductID
)
GROUP BY CustomerID
ORDER BY TotalCost DESC;
```