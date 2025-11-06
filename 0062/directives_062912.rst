.. file-id: 62912
.. generated: 2025-11-06T03:45:12.997535Z

Directive Stress Suite
======================

.. code-block:: toml

    a = 1
b = 2

.. separator: 9

.. bad123::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.

.. separator: 1

.. code-block:: yaml

    key: value
.. XXX::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. note::
    First line.
    Second line.
Paragraph immediately without blank line

.. separator: 2

.. code-block:: bash

    echo hello
.. code-block:: python
print('no indent under code-block')
.. figure:: /images/fig_14.png
    :align: center
    :width: 50%

    Caption with *emphasis*.
.. code-block:: python
print('no indent under code-block')
.. note::

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. note::

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
.. note::

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. code-block:: python
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. code-block:: bash

    echo hello

.. separator: 6

.. no_such::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.

.. separator: 7

.. image:: /images/example_9.png
    :alt: icon
    :align: left
    :width: 120px
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. image:: /images/example_7.png
    :alt: example
    :align: left
    :width: 480px

.. separator: 10

.. code-block:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.

.. separator: 5

.. admonition:: Important

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Curabitur sodales ligula in libero.
.. note::

    Duis sagittis ipsum. Praesent mauris.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Curabitur sodales ligula in libero.
.. note::

    Nulla quis sem at nibh elementum imperdiet.

.. separator: 4

.. code-block:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.

.. separator: 1

.. image:: /images/example_3.png
    :alt: example
    :align: left
    :width: 480px
.. admonition:: FYI

    Curabitur sodales ligula in libero.
.. figure:: /images/fig_11.png
    :align: right
    :width: 75%

    Caption with *emphasis*.

.. separator: 1

.. image:: /images/example_8.png
    :alt: icon
    :align: center
    :width: 75%
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. note::
    First line.
    Second line.
Paragraph immediately without blank line

.. separator: 1

.. code-block:: python
print('no indent under code-block')
.. code-block:: json

    { "k": "v" }

.. separator: 6

.. note::

    Curabitur sodales ligula in libero.
Nulla quis sem at nibh elementum imperdiet.
.. code-block:: rust

    fn main() { println!("hello"); }
.. image:: /images/example_7.png
    :alt: figure
    :align: right
    :width: 75%
.. note::

    Nulla quis sem at nibh elementum imperdiet.
Fusce nec tellus sed augue semper porta.
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. image:: /images/example_9.png
    :alt: diagram
    :align: center
    :width: 120px
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. note::

