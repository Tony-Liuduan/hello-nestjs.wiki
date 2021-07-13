# TypeORM

> https://typeorm.biunav.com/zh/#%E8%B4%A1%E7%8C%AE

## 建表

* 模型
* 实体 （建表 Entity）
* 列表 （Column）
  * 列数据类型 ？？
* 主键 （PrimaryColumn）
* 自动主键 （PrimaryGeneratedColumn）
* 关联关系
  * 一对一 （OneToOne）
    * JoinColumn：指定这是关系的所有者方
    * cascade
  * 一对多 （OneToMany）| 多对一 （ManyToOne）
    * `OneToMany` 总是反向的, 并且总是与 `ManyToOne`一起出现
  * 多对多 （ManyToMany）
    * JoinTable：指定这是关系的所有者方

```ts
import { Entity, Column, PrimaryColumn, PrimaryGeneratedColumn } from "typeorm";

@Entity() // 建表：@Entry 为此类模型创建数据库表，这样建完的表，没有字段属于一列
export class Photo { // 模型：Photo 
    // @PrimaryColumn() // 列表主键，每个实体必须至少有一个主键列。这是必须的，你无法避免。要使列成为主键
  	@PrimaryGeneratedColumn() // 列表主键， id 自动生成
    id: number;

    @Column({ // 列表
      	length: 100 // 字符串被映射到一个 varchar(100)类型
    }) 
    name: string;

		@Column("text")
    description: string;

    @Column()
    filename: string;

		@Column("double")
    views: number;

    @Column()
    isPublished: boolean;
  
  	@Column("int")
    height: number;

    @Column("int")
    width: number;
  	
 		// @OneToOne((type) => Author) // 与另一个类创建一对一的关系
  	// @OneToOne((type) => Author (auhor) => author.photo) // 在 Photo 和 Author 之间建立双向关系
  	@OneToMany((type) => Photo, (photo) => photo.author) // 在 Photo 和 Author 之间建立一对多向关系 
    @JoinColumn() // 在关系的所有者方面需要使用@JoinColumn 装饰器，关系的拥有方包含数据库中具有外键的列
  	author: Author;
  
  	@ManyToMany((type) => Album, (album) => album.photos) // 多对多关系
    albums: Album[];
}



@Entity()
export class Author {
    /* ... other columns */

    @OneToOne((type) => Photo (photo) => photo.author, { // 在 Photo 和 Author 之间建立双向关系
      cascade: true // 保存 author 的同时保存 photo，不需要手动显示保存 photo 一遍
    }) 
    photo: Photo;
  	
  	@ManyToOne((type) => Author, (author) => author.photos) // 多对一
  	photos: Photo[];
}


@Entity()
export class Album {
    @PrimaryGeneratedColumn()
    id: number;

    @Column()
    name: string;

    @ManyToMany((type) => Photo, (photo) => photo.albums)
    @JoinTable()
    photos: Photo[];
}
```

## 🔗数据库

```typescript
import { createConnection } from "typeorm";
import { Photo } from "./entity/Photo";

createConnection(/*...*/)
    .then(async (connection) => {
        let photo = new Photo();
        photo.name = "Me and Bears";
        photo.description = "I am near polar bears";
        photo.filename = "photo-with-bears.jpg";
        photo.views = 1;
        photo.isPublished = true;
				
  			// bad:
        // await connection.manager.save(photo);
        // console.log("Photo has been saved");

  			// CRUD 操作：
  
  			// better:
  			let photoRepository = connection.getRepository(Photo);
	
  			// create | update
        await photoRepository.save(photo);
  			// find
        let savedPhotos = await photoRepository.find();
  			// findOne
  			let photoToRemove = await photoRepository.findOne(1);
  			// remove
        await photoRepository.remove(photoToRemove);
  			
  			// 取出关系对象的数据
  			let authorRepository = connection.getRepository(Author);
  			// 每个 author 将包含其 photo
  			let authors = await authorRepository.find({ relations: ["photo"] });
  			
    })
    .catch((error) => console.log(error));
```