/**
 * @author Deepkolos / https://github.com/deepkolos
 *
 * Cloud Outlaws: three.js'teki asil havuz isciden yanit gelmezse sonsuza kadar bekliyordu
 * (cokme dinlenmiyor, sure yok); oyun 60 sn yukleme ekraninda kaliyordu. Burada:
 * - coken iscinin yerine hemen yenisi gelir, is yeniden verilir;
 * - susan iscinin isi bir yenisine de verilir, eskisi oldurulmez: hangisi once yanitlarsa o gecerli (yavas telefon);
 * - uc denemede de olmazsa is hata verir, oyun eski gorunumle acilir.
 */

const BEKLE = [ 10000, 15000, 20000 ];

export class WorkerPool {

	constructor( pool = 4 ) {

		this.pool = pool;
		this.queue = [];
		this.slots = [];
		this.workerCreator = null;

	}

	setWorkerCreator( workerCreator ) {

		this.workerCreator = workerCreator;

	}

	setWorkerLimit( pool ) {

		this.pool = pool;

	}

	// transfer bilerek kullanilmaz: is yeniden verilebilsin diye asil veri burada kalir
	postMessage( msg ) {

		return new Promise( ( resolve, reject ) => {

			this.queue.push( { resolve, reject, msg, tries: 0, done: false, old: [] } );
			this._next();

		} );

	}

	_next() {

		for ( let i = 0; i < this.pool && this.queue.length; i ++ ) {

			const slot = this.slots[ i ] || ( this.slots[ i ] = { worker: null, task: null, timer: 0 } );
			if ( ! slot.task ) this._run( slot, this.queue.shift() );

		}

	}

	_run( slot, task ) {

		slot.task = task;
		const wait = BEKLE[ task.tries ++ ];

		try {

			if ( ! slot.worker ) slot.worker = this._create( slot );
			slot.worker.postMessage( task.msg );
			slot.timer = setTimeout( () => this._fail( slot, slot.worker, new Error( 'isci yanit vermedi' ), true ), wait );

		} catch ( e ) {

			this._fail( slot, slot.worker, e, false );

		}

	}

	_create( slot ) {

		const worker = this.workerCreator();

		worker.addEventListener( 'message', ( msg ) => {

			if ( slot.worker === worker ) {

				const task = slot.task;
				clearTimeout( slot.timer );
				slot.task = null;
				if ( task ) this._finish( task, msg );
				this._next();

			} else if ( worker._task ) {

				// yavas isci yine de yanitladi: calistigi belli, yerini geri alir (yedegi bastan baslatmak daha uzun surer)
				const task = worker._task;
				worker._task = null;
				task.old.splice( task.old.indexOf( worker ), 1 );

				if ( slot.task === task ) {

					clearTimeout( slot.timer );
					if ( slot.worker ) slot.worker.terminate();
					slot.worker = worker;
					slot.task = null;

				} else worker.terminate();

				this._finish( task, msg );
				this._next();

			}

		} );

		worker.addEventListener( 'error', ( e ) => {

			if ( slot.worker === worker ) this._fail( slot, worker, new Error( 'isci coktu: ' + ( e && e.message ) ), false );

		} );

		return worker;

	}

	_finish( task, msg ) {

		if ( ! task.done ) {

			task.done = true;
			task.resolve( msg );

		}

		this._drop( task );

	}

	_drop( task ) {

		for ( const w of task.old ) {

			w._task = null;
			w.terminate();

		}

		task.old.length = 0;

	}

	_fail( slot, worker, error, silent ) {

		const task = slot.task;
		clearTimeout( slot.timer );
		slot.worker = slot.task = null;

		if ( worker ) {

			if ( silent && task && ! task.done ) {

				worker._task = task;
				task.old.push( worker );

			} else worker.terminate();

		}

		if ( task && ! task.done ) {

			if ( task.tries < BEKLE.length ) {

				this._run( slot, task );
				return;

			}

			task.done = true;
			this._drop( task );
			task.reject( error );

		}

		this._next();

	}

	dispose() {

		for ( const slot of this.slots ) {

			if ( ! slot ) continue;
			clearTimeout( slot.timer );
			if ( slot.task ) this._drop( slot.task );
			if ( slot.worker ) slot.worker.terminate();

		}

		this.slots.length = 0;
		this.queue.length = 0;

	}

}
