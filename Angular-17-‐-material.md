import { Directive, ElementRef, HostListener } from '@angular/core';
import { NgControl } from '@angular/forms';

@Directive({
  selector: '[dateInputMask]',
  standalone: true
})
export class DateInputMaskDirective {
  constructor(
    private el: ElementRef,
    private ngControl: NgControl
  ) { }

  @HostListener('input', ['$event'])
  onInput(event: InputEvent): void {
    const input = event.target as HTMLInputElement;
    let value = input.value.replace(/\D/g, ''); // Remove non-digits

    if (value.length > 8) {
      value = value.substring(0, 8);
    }

    // Format the date
    let formattedValue = '';
    
    if (value.length >= 1) {
      formattedValue += value.substring(0, Math.min(2, value.length));
    }
    
    if (value.length > 2) {
      formattedValue += '/' + value.substring(2, Math.min(4, value.length));
    }
    
    if (value.length > 4) {
      formattedValue += '/' + value.substring(4, 8);
    }

    // Update input value
    input.value = formattedValue;

    // Update form control value
    if (this.ngControl.control) {
      this.ngControl.control.setValue(formattedValue, { emitEvent: false });
    }
  }

  @HostListener('keydown', ['$event'])
  onKeyDown(event: KeyboardEvent): void {
    // Allow: backspace, delete, tab, escape, enter, ctrl+a, home, end, left, right
    const allowedKeys = [
      'Backspace', 'Delete', 'Tab', 'Escape', 'Enter', 
      'Home', 'End', 'ArrowLeft', 'ArrowRight'
    ];

    if (
      allowedKeys.includes(event.key) || // Allow special keys
      (event.key === 'a' && event.ctrlKey === true) || // Allow: Ctrl+A
      (event.key === 'c' && event.ctrlKey === true) || // Allow: Ctrl+C
      (event.key === 'v' && event.ctrlKey === true) || // Allow: Ctrl+V
      (event.key === 'x' && event.ctrlKey === true) // Allow: Ctrl+X
    ) {
      return;
    }

    // Allow only numbers
    if (!/[0-9]/.test(event.key)) {
      event.preventDefault();
    }
  }

  @HostListener('blur')
  onBlur(): void {
    if (this.ngControl.control) {
      const value = this.ngControl.control.value;
      if (value) {
        // Validate date format
        const datePattern = /^(\d{2})\/(\d{2})\/(\d{4})$/;
        const matches = value.match(datePattern);
        
        if (matches) {
          const day = parseInt(matches[1], 10);
          const month = parseInt(matches[2], 10);
          const year = parseInt(matches[3], 10);
          
          const isValid = 
            day >= 1 && day <= 31 &&
            month >= 1 && month <= 12 &&
            year >= 1900 && year <= 2100;
            
          if (!isValid) {
            this.ngControl.control.setErrors({ invalidDate: true });
          }
        } else {
          this.ngControl.control.setErrors({ invalidFormat: true });
        }
      }
    }
  }
}