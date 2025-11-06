.. file-id: 66288
.. generated: 2025-11-06T03:45:13.802724Z

Directive Stress Suite
======================

.. code-block:: python

    print('hello')

.. separator: 8

.. code-block:: json

    { "k": "v" }
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. code-block:: python
print('no indent under code-block')
.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. code-block:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. note::

    Curabitur sodales ligula in libero.
Duis sagittis ipsum. Praesent mauris.
.. note::

    Mauris massa. Vestibulum lacinia arcu eget nulla.
Nulla quis sem at nibh elementum imperdiet.
.. note::

    Nulla quis sem at nibh elementum imperdiet.
.. figure:: /images/fig_21.png
    :align: center
    :width: 120px

    Test only.
.. note::

    Fusce nec tellus sed augue semper porta.
.. code-block:: toml

    a = 1
b = 2
.. figure:: /images/fig_30.png
    :align: center
    :width: 75%

    Caption with :code:`inline`.
.. image:: /images/example_5.png
    :alt: example
    :align: right
    :width: 50%
.. figure:: /images/fig_42.png
    :align: left
    :width: 240px

    Performance case.

.. separator: 7

.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. code-block:: python
print('no indent under code-block')
.. code-block:: rust

    fn main() { println!("hello"); }
.. XXX::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. code-block:: rust

    fn main() { println!("hello"); }

.. separator: 2

.. note::

    Nulla quis sem at nibh elementum imperdiet.
.. code-block:: python
print('no indent under code-block')

.. separator: 8

.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. note::

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. code-block:: toml

    a = 1
b = 2
.. note::

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Nulla quis sem at nibh elementum imperdiet.
.. figure:: /images/fig_39.png
    :align: right
    :width: 75%

    Caption with :code:`inline`.
.. figure:: /images/fig_65.png
    :align: left
    :width: 120px

    Sample caption.
.. image:: /images/example_5.png
    :alt: figure
    :align: right
    :width: 120px

.. separator: 9

.. image:: python
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. code-block:: python
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. note::

    Curabitur sodales ligula in libero.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. figure:: /images/fig_53.png
    :align: center
    :width: 50%

    Performance case.

.. separator: 2

.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. admonition:: Important

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Nulla quis sem at nibh elementum imperdiet.
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. note::

    Curabitur sodales ligula in libero.

.. separator: 9

.. code-block:: toml

    a = 1
b = 2
.. note::

    Fusce nec tellus sed augue semper porta.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Curabitur sodales ligula in libero.
.. admonition:: Note

