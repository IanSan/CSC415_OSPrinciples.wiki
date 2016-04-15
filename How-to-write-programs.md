## Example: echo, prints given arguments to stdout
	//Inside echo.js
	fs.put("/echo", [
		[open, ["stdout", "w", "fp"]],
		[set, ["buffer", ""]],	//A
		[function(pcb, argv) {
				var args = pcb.get("argv");
				args.shift();   //shifts out "echo"
				if (args.length > 0) {
					pcb.set("buffer", args.join(" ") + "\n");		//B
				}
		}, []],
		[write, ["fp", "buffer"]],
		[close, ["fp"]]
	]);



## The c translation:
	foo() {
		argv
		//argv[0] is "echo"
		buffer = argv[1] + " " + argv[2] ... +"\n";	//B
	}

	int main(int argc, char** argv) {
		FILE* fp;
		fopen(stdout, "w", fp);
		char[] buffer = {};	//A
		foo();
		write(fp, buffer);
		close(fp);
	}
