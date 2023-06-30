# Template command

В каждой команде есть:

- получение персистентного объекта
- сохранение предыдущего состояния (memento) на случай undo
- применение и откат изменений
- отметка измененных объектов флагом dirty
- отправка уведомлений о произошедшем изменении
- распространение изменений оригинального объекта на клоны (синхронизация)

Варианты имплементации:




[Template method pattern](https://en.wikipedia.org/wiki/Template_method_pattern)

```cpp
class AbstractCommand
{
public:
	AbstractCommand()
	{
	}

	void Execute(aContext)
	{
		BeginOfExecute();
		RealObject();
		DoExecute();
		MarkDirty();
		Notify();  // отправка уведомлений должна идти в последнюю очередь, когда все уже сделано.
		EndOfExecute();
	}

	void Unexecute(aContext)
	{
		BeginOfUnexecute();
		DoUnexecute();
		EndOfUnexecute();
	}

protected:
	virtual void BeginOfExecute() = 0;
	virtual void RealObject() = 0;
	virtual void DoExecute() = 0;
	virtual void MarkDirty() = 0;
	virtual void Notify() = 0;
	virtual void EndOfExecute() = 0;
}
```




# Команды как приказы

Команда - это сообщение (message). 
Как и event. 
Команда содержит только данные. 
Приказ, который надо выполнить. 
Кто его будет выполнять уже другая история.

В зависимости от движка могут быть разные исполнители.
Можно даже перейти на другой движок, команды останутся прежними.

Должен быть процессор, который получает эти сообщения и обрабатывает. 
При таком подходе процессор может накапливать сообщения и потом делать batch processing. 

С другой стороны есть смысл держать данные и код, который с ними работает в одном месте - классе команды.

Команда может применяться к Single Data. 
Но в логике обработки может быть например, проход по всей сцене. 
В целях оптимизации при реализации подхода SIMD этот проход следовало было делать один раз для всех команд. Например у процессора при обработке мог бы быть общий этап.

У команд можно добавить [шаблонный метод](https://ru.wikipedia.org/wiki/%D0%A8%D0%B0%D0%B1%D0%BB%D0%BE%D0%BD%D0%BD%D1%8B%D0%B9_%D0%BC%D0%B5%D1%82%D0%BE%D0%B4_(%D1%88%D0%B0%D0%B1%D0%BB%D0%BE%D0%BD_%D0%BF%D1%80%D0%BE%D0%B5%D0%BA%D1%82%D0%B8%D1%80%D0%BE%D0%B2%D0%B0%D0%BD%D0%B8%D1%8F)) `BeforeApply`/`AfterApply` который бы исполнялся один раз для набора команд. Такой метод мог бы быть статическим.

```cpp
class AbstractInstruction
{
protected:
	virtual void BeginOfOperateOnSingleData() = 0;
	virtual void DoOperateOnSingleData() = 0;
	virtual void EndOfOperateOnSingleData() = 0;

	virtual void BeginOfOperateOnMultipleData() = 0;
	virtual void DoOperateOnMultipleData()
	{
		for ()
		{
			BeginOfOperateOnSingleData();
			DoOperateOnSingleData();
			EndOfOperateOnSingleData();
		}
	}
	virtual void EndOfOperateOnMultipleData() = 0;
}
```




# Стандартные команды

Ввод/вывод команд должен быть стандартизован.
Например, каждая команда принимает первым аргументом ID редактрируемого объекта.
Тогда при создании команды из ViewModel первый аргумент можно передавать неявно.

Вход:

- ID редактируемого объекта / адрес редактируемого объекта
- редактируемое свойство / адрес редактируемого свойства
- тип операции редактирования: create, update, delete
- новое значение

Выход:

- ID редактируемого объекта
- результат редактирования

Ввод/вывод для команды может быть представлен как набор параметров/свойств.

```cpp
std::vector<AbstractParameter> m_input;
std::vector<AbstractParameter> m_output;
```

При таком подходе вывод одной команды может служить вводом для другой.
Из команд можно будет собирать цепочки. Цепочка из команд может быть новой составной командой.
Если текущей команде недостаточно входных данных от результатов выполнения предыдущей, то она просто прекращает свое выполнение.
Можно сделать визуальный редактор для построения обработки из таких команд как элементов холста.
Или команда может ждать ввод от двух других.

```cpp
template<typename TCommand, typename... Ts>
ExecutionContext Invoke<TCommand>(Ts&&...);

(*this)
	.Invoke<CreateCamera>()
	.Invoke<SetPosition>(1, 2, 3)
;
```

В контексте остаются результаты выполнения команды и подаются на вход следующей команде.
