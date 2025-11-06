.. file-id: 8460
.. generated: 2025-11-06T03:45:02.485740Z

Directive Stress Suite
======================

.. no_such::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. XXX::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.

.. separator: 3

.. code-block:: python
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent

.. separator: 2

.. code-block:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. image:: /images/example_2.png
    :alt: example
    :align: center
    :width: 75%
.. note::

    Duis sagittis ipsum. Praesent mauris.
Curabitur sodales ligula in libero.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. admonition:: Important

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. code-block:: python

    print('hello')

.. separator: 9

.. note::

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Duis sagittis ipsum. Praesent mauris.
Mauris massa. Vestibulum lacinia arcu eget nulla.
.. code-block:: python
print('no indent under code-block')

.. separator: 10

.. code-block:: python
print('no indent under code-block')

.. separator: 5

.. code-block:: yaml

    key: value
.. code-block:: json

    { "k": "v" }

.. separator: 9

.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. code-block:: text

    console.log("hello")

.. separator: 3

.. code-block:: rust

    fn main() { println!("hello"); }

.. separator: 5

.. figure:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.

.. separator: 1

.. code-block:: python
print('no indent under code-block')
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. code-block:: python
print('no indent under code-block')
.. admonition:: python
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. no_such::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. figure:: /images/fig_19.png
    :align: right
    :width: 120px

    Caption with :code:`inline`.

.. separator: 9

.. image:: /images/example_1.png
    :alt: example
    :align: right
    :width: 75%
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways

.. separator: 7

.. ???::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. code-block:: text

    console.log("hello")

.. separator: 5

.. code-block:: toml

    a = 1
b = 2

.. separator: 3

.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. note::

    Fusce nec tellus sed augue semper porta.
Duis sagittis ipsum. Praesent mauris.
Curabitur sodales ligula in libero.
.. code-block:: json

    { "k": "v" }
.. note::

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Curabitur sodales ligula in libero.
.. code-block:: rust

    fn main() { println!("hello"); }
.. image:: /images/example_9.png
    :alt: diagram
    :align: center
    :width: 240px
.. figure:: /images/fig_17.png
    :align: left
    :width: 50%
